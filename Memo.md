Welcome to the vehicle-fleet-demo wiki!

```
cf dev start -m 12288

mvn clean package -DskipTests=true



serivce-brokers/fakse-p-mongodb
cf push
cf create-service-broker p-mongodb fake fake http://fake-p-mongodb.local.pcfdev.io
cf enable-service-access p-mongodb
platform/configserver
cf push
./cups.sh
platfomr/eureka
./cups.sh
cf push
fleet-location-service
cf create-service p-mysql 512mb fleet-demo-mysql
cf push
service-location-service
cf create-service p-mongodb standard fleet-demo-mongoldb
cf push
fleet-location-ws
cf create-service p-rabbitmq standard fleet-demo-rabbitmq
cf push
fleet-location-simulator
cf push
dashboard
cf push
platform/dataflow-server
cf create-service p-rabbitmq standard fleet-demo-rabbitmq
cf create-service p-redis shared-vm fleet-demo-redis
cf create-service p-mysql 512mb fleet-demo-stream-db
cf push
http://fleet-demo-dataflow-server.local.pcfdev.io/dashboard
dataflow-shell
wget http://repo.spring.io/milestone/org/springframework/cloud/spring-cloud-dataflow-shell/1.0.0.RC1/spring-cloud-dataflow-shell-1.0.0.RC1.jar
java -jar spring-cloud-dataflow-shell-1.0.0.RC1.jar
dataflow config server http://fleet-demo-dataflow-server.local.pcfdev.io/
app import --uri https://github.com/making/vehicle-fleet-demo/raw/master/platform/dataflow-server/src/main/resources/stream-apps.properties
dataflow-dashboard
create stream tab
ingest=http | fleet-location-updater --fleet-prefix=fleet-demo- | rabbit --rabbit.routingKey=fleet --rabbit.exchange=fleet
create (do not check “Deploy stream(s)”)
definitions tab
Deploy
app.fleet-location-updater.spring.cloud.deployer.cloudfoundry.services=fleet-demo-configserver,fleet-demo-eureka
./insert-data.sh
Simulator
http://fleet-demo-fleet-location-simulator.local.pcfdev.io
Start simulation
http://fleet-demo-dashboard.local.pcfdev.io
```