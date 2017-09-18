### Login to PWS(Cloud Foundry)

```
$ cf login -a api.run.pivotal.io
...
```

### Build

```
$ ./mvnw clean package
...
```

### Deploy to PWS(Cloud Foundry)

```
$ cf push jpetstore -p target/mybatis-spring-boot-jpetstore-1.1.0-SNAPSHOT.jar
...
```