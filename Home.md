**Welcome to the Publish BOM to Maven Central wiki!**

***

While publishing the artifacts to Maven central, it is advised to sign them to ensure it is not hampered.

### Install GPG – GnuPG If doesn’t exists
### Check version in command line or GitBash
`gpg --version`
    
### Generate gpg key
  `gpg --gen-key #use defaults with 4096 as key size`  

  `gpg --list-secret-keys --keyid-format LONG`

### Update Maven settings.xml with keyname generated and passphrase used while creating.  
`<settings>  

	……
    <profiles>  
        ……
     <profile>
         <id>ossrh</id>
         <activation>
             <activeByDefault>true</activeByDefault>
         </activation>
         <properties>
             <gpg.executable>gpg</gpg.executable>
			 <gpg.keyname>key</gpg.keyname>
             <gpg.passphrase>MySecretPassphrase</gpg.passphrase>
         </properties>
     </profile>
        ……
    </profiles>
    ……
</settings> ` 


### If BOM is being published, In pom.xml, set packaging as pom

### Run following commands
`mvn release:prepare -P ossrh`  

`mvn release:perform -P ossrh`