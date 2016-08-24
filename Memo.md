Welcome to the vehicle-fleet-demo wiki!

The following procedure is only for **PCF Dev**.

``` console
cf dev start -m 12288

mvn clean package -DskipTests=true

cd serivce-broker/fakse-p-mongodb
cf push
cf create-service-broker p-mongodb fake fake http://fake-p-mongodb.local.pcfdev.io
cf enable-service-access p-mongodb

cd ../../platform/configserver
cf push
./cups.sh

cd ../../platfomr/eureka
./cups.sh
cf push

cd ../../fleet-location-service
cf create-service p-mysql 512mb fleet-demo-mysql
cf push

cd ../service-location-service
cf create-service p-mongodb standard fleet-demo-mongodb
cf push

cd ../fleet-location-ws
cf create-service p-rabbitmq standard fleet-demo-rabbitmq
cf push

cd ../fleet-location-simulator
cf push

cd ../dashboard
cf push
```

``` console
$ cf apps
admin として組織 pcfdev-org / スペース pcfdev-space 内のアプリを取得しています...
OK

名前                                  要求された状態   インスタンス   メモリー   ディスク   URL
fake-p-mongodb                        started          1/1            32M        512M       fake-p-mongodb.local.pcfdev.io
fleet-demo-config-server              started          1/1            512M       512M       fleet-demo-config-server.local.pcfdev.io
fleet-demo-eureka-server              started          1/1            512M       512M       fleet-demo-eureka-server.local.pcfdev.io
fleet-demo-fleet-location-service     started          1/1            512M       512M       fleet-demo-fleet-location-service.local.pcfdev.io
fleet-demo-service-location-service   started          1/1            512M       512M       fleet-demo-service-location-service.local.pcfdev.io
fleet-demo-fleet-location-ws          started          1/1            1G         512M       fleet-demo-fleet-location-ws.local.pcfdev.io
fleet-demo-fleet-location-simulator   started          1/1            1G         512M       fleet-demo-fleet-location-simulator.local.pcfdev.io
fleet-demo-dashboard                  started          1/1            1G         512M       fleet-demo-dashboard.local.pcfdev.io

$ cf services
admin として組織 pcfdev-org / スペース pcfdev-space 内のサービスを取得しています...
OK

名前                      サービス       プラン     バインド済みアプリ                                                                                                                                                                          最後の操作
fleet-demo-configserver   ユーザー提供              fleet-demo-eureka-server, fleet-demo-fleet-location-service, fleet-demo-service-location-service, fleet-demo-fleet-location-ws, fleet-demo-fleet-location-simulator, fleet-demo-dashboard
fleet-demo-eureka         ユーザー提供              fleet-demo-eureka-server, fleet-demo-fleet-location-service, fleet-demo-service-location-service, fleet-demo-fleet-location-ws, fleet-demo-fleet-location-simulator, fleet-demo-dashboard
fleet-demo-mysql          p-mysql        512mb      fleet-demo-fleet-location-service                                                                                                                                                           create は成功しました
fleet-demo-mongodb        p-mongodb      standard   fleet-demo-service-location-service                                                                                                                                                         update は成功しました
fleet-demo-rabbitmq       p-rabbitmq     standard   fleet-demo-fleet-location-ws                                                                                                                                                                create は成功しました
```

``` console
cd ../platform/dataflow-server
#cf create-service p-rabbitmq standard fleet-demo-rabbitmq
cf create-service p-redis shared-vm fleet-demo-redis
cf create-service p-mysql 512mb fleet-demo-stream-db
cf push
```

```
wget http://repo.spring.io/release/org/springframework/cloud/spring-cloud-dataflow-shell/1.0.0.RELEASE/spring-cloud-dataflow-shell-1.0.0.RELEASE.jar
java -jar spring-cloud-dataflow-shell-1.0.0.RELEASE.jar
```

```
dataflow config server http://fleet-demo-dataflow-server.local.pcfdev.io/
app import --uri https://github.com/making/vehicle-fleet-demo/raw/master/platform/dataflow-server/src/main/resources/stream-apps.properties
```

```
http://fleet-demo-dataflow-server.local.pcfdev.io/dashboard
create stream tab
ingest=http | fleet-location-updater --fleet-prefix=fleet-demo- | rabbit --rabbit.routingKey=fleet --rabbit.exchange=fleet
create (do not check “Deploy stream(s)”)
definitions tab
Deploy
app.fleet-location-updater.spring.cloud.deployer.cloudfoundry.services=fleet-demo-configserver,fleet-demo-eureka
```

``` console
$ cf apps
admin として組織 pcfdev-org / スペース pcfdev-space 内のアプリを取得しています...
OK

名前                                            要求された状態   インスタンス   メモリー   ディスク   URL
fake-p-mongodb                                  started          1/1            32M        512M       fake-p-mongodb.local.pcfdev.io
fleet-demo-config-server                        started          1/1            512M       512M       fleet-demo-config-server.local.pcfdev.io
fleet-demo-eureka-server                        started          1/1            512M       512M       fleet-demo-eureka-server.local.pcfdev.io
fleet-demo-fleet-location-service               started          1/1            512M       512M       fleet-demo-fleet-location-service.local.pcfdev.io
fleet-demo-service-location-service             started          1/1            512M       512M       fleet-demo-service-location-service.local.pcfdev.io
fleet-demo-fleet-location-ws                    started          1/1            1G         512M       fleet-demo-fleet-location-ws.local.pcfdev.io
fleet-demo-fleet-location-simulator             started          1/1            1G         512M       fleet-demo-fleet-location-simulator.local.pcfdev.io
fleet-demo-dashboard                            started          1/1            1G         512M       fleet-demo-dashboard.local.pcfdev.io
fleet-demo-dataflow-server                      started          1/1            1G         2G         fleet-demo-dataflow-server.local.pcfdev.io
dataflow-server-ingest-rabbit                   started          1/1            1G         1G         dataflow-server-ingest-rabbit.local.pcfdev.io
dataflow-server-ingest-fleet-location-updater   started          1/1            1G         1G         dataflow-server-ingest-fleet-location-updater.local.pcfdev.io
dataflow-server-ingest-http                     started          1/1            1G         1G         dataflow-server-ingest-http.local.pcfdev.io

$ cf services
admin として組織 pcfdev-org / スペース pcfdev-space 内のサービスを取得しています...
OK

名前                      サービス       プラン      バインド済みアプリ                                                                                                                                                                                                                                                     最後の操作
fleet-demo-eureka         ユーザー提供               fleet-demo-eureka-server, fleet-demo-fleet-location-service, fleet-demo-service-location-service, fleet-demo-fleet-location-ws, fleet-demo-fleet-location-simulator, fleet-demo-dashboard, fleet-demo-dataflow-server, dataflow-server-ingest-fleet-location-updater
fleet-demo-mysql          p-mysql        512mb       fleet-demo-fleet-location-service                                                                                                                                                                                                                                      create は成功しました
fleet-demo-mongodb        p-mongodb      standard    fleet-demo-service-location-service                                                                                                                                                                                                                                    update は成功しました
fleet-demo-rabbitmq       p-rabbitmq     standard    fleet-demo-fleet-location-ws, fleet-demo-dataflow-server, dataflow-server-ingest-rabbit, dataflow-server-ingest-fleet-location-updater, dataflow-server-ingest-http                                                                                                    create は成功しました
fleet-demo-stream-db      p-mysql        512mb       fleet-demo-dataflow-server, dataflow-server-ingest-rabbit, dataflow-server-ingest-fleet-location-updater, dataflow-server-ingest-http                                                                                                                                  create は成功しました
fleet-demo-redis          p-redis        shared-vm   fleet-demo-dataflow-server, dataflow-server-ingest-rabbit, dataflow-server-ingest-fleet-location-updater, dataflow-server-ingest-http                                                                                                                                  create は成功しました
fleet-demo-configserver   ユーザー提供               fleet-demo-eureka-server, fleet-demo-fleet-location-service, fleet-demo-service-location-service, fleet-demo-fleet-location-ws, fleet-demo-fleet-location-simulator, fleet-demo-dashboard, fleet-demo-dataflow-server, dataflow-server-ingest-fleet-location-updater
```

``` console
./insert-data.sh
```

```
Simulator
http://fleet-demo-fleet-location-simulator.local.pcfdev.io
Start simulation
http://fleet-demo-dashboard.local.pcfdev.io
```

If you want to use this demo on other platforms, 
fork https://github.com/making/vehicle-config-repo and change domain in

* insert-data.sh
* cups.sh
* dataflow-server.yml (in forked repo)
* application.yml in config-server (change `spring.cloud.config.server.git.uri`)
* bootstrap.yml (change `label` if needed)

hint https://github.com/making/vehicle-fleet-demo/commit/bdbc63cbbf7e21560423889ba5ce454a3dfcbea1

And obviously, you should not use my fake mongo service broker :P.
