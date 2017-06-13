|[[Home]]|
|:---|

# Deploy & Distribution

ADAL are available in [bintray](https://bintray.com/massivedisaster/maven).

To deploy and distribute the artifacts in jcenter you need to do the follow steps:

* 1º Edit `configuration.json` and increment `version` add user credentials.
* 2º Run `java -jar BintrayDeployAutomator.jar -u username -k password`

NOTE: For new added modules you must login in bintray site and add the module to jCenter manually.