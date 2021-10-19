#### Configure Web phone URL
   * In vicidial ADMINISTRATION page change Admin->System Settings->Webphone URL: to PBXWebPhone/index.php

#### Specify Web Socket URL:
  * Admin->Servers->\<Dialler server\>-> Web Socket URL: to "wss://\<server domain name\>:8089/ws"

#### Enable Web phone in phone config
   * In vicidial ADMINISTRATION page change Admin->Phones->"Set As Webphone" to "Y"

#### Add ssl configuration to phone config
   * In vicidial ADMINISTRATION page go to Admin->Phones
   * Select Template ID:  SIP_generic
   * Add following config to Conf Override:

    ````ini
        avpf=yes
        encryption=yes
        icesupport=yes
        avpf=yes
        nat=comedia
        directmedia=no
        dtlsenable=yes
        dtlsverify=no
        dtlscertfile=/path/to/your/cert.pem
        dtlsprivatekey=/path/to/your/privkey.pem
        dtlssetup=actpass
    ````
    **NOTE:** Change /patch/to/your/*.pem to correct path on your server