## Preparation for release
```sh
% cd enkan-parent
% mvn versions:set -DremoveSnapshot=true
% mvn install
% mvn versions:update-property -Dproperty=enkan.version
```

kotowari-crud

```sh
% mvn versions:update-parent -DremoveSnapshot=true
% mvn versions:update-property -Dproperty=enkan.version
```

kotowari-archetype

```sh
% mvn versions:update-parent -DremoveSnapshot=true
% perl -pi -e "s/0.2.0-SNAPSHOT/0.2.0/g" src/main/resources/archetype-resources/pom.xml
```

## Deployment to Maven central

```sh
% mvn -Prelease,\!dev clean deploy -DstagingDescription="0.2.0"
```