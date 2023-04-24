# `sipconfig` Info


#### sipconfig - Digitized Paper 

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<SipConfig xmlns="http://www.preservica.com/xipbuilder/sipconfig/v1">
		<ManifestationConfig>
				<FolderPrefix>processed</FolderPrefix>
				<TypeRef>1</TypeRef>
		</ManifestationConfig>
		<ManifestationConfig>
				<FolderPrefix>pdf</FolderPrefix>
				<TypeRef>2</TypeRef>
		</ManifestationConfig>
</SipConfig>

```

#### sipconfig - Multi-representation video

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<SipConfig xmlns="http://www.preservica.com/xipbuilder/sipconfig/v1">
		<ManifestationConfig>
				<FolderPrefix>Master</FolderPrefix>
				<TypeRef>1</TypeRef>
		</ManifestationConfig>
		<ManifestationConfig>
				<FolderPrefix>Mezzanine</FolderPrefix>
				<TypeRef>2</TypeRef>
		</ManifestationConfig>
		<ManifestationConfig>
				<FolderPrefix>Access</FolderPrefix>
				<TypeRef>2</TypeRef>
		</ManifestationConfig>
</SipConfig>
```


A sipconfig file that conforms to Preservica sipconfig [schema](https://raw.githubusercontent.com/decirella/yesc/main/assets/SipConfig.xsd)

### sipconfig Schema

```xsd
<?xml version="1.0" encoding="utf-8"?>
<!--
  ~ (c) Copyright 2015 Tessella.com
  ~ All rights reserved.
  ~
  ~ Project: 5122/SDB
  ~ SDB4
  ~
  ~ Developed By:
  ~ Tessella Support Services
  ~ 26 The Quadrant
  ~ Abingdon Science Park
  ~ Abingdon
  ~ OX14 3YS
  ~
  ~ email:  info@tessella.com
  ~ web:    www.tessella.com
  -->

<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           xmlns="http://www.preservica.com/xipbuilder/sipconfig/v1"
           xmlns:scf="http://www.preservica.com/xipbuilder/sipconfig/v1"
           targetNamespace="http://www.preservica.com/xipbuilder/sipconfig/v1"
           elementFormDefault="qualified" attributeFormDefault="unqualified">

    <xs:element name="SipConfig">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="ManifestationConfig" type="scf:manifestationConfig" minOccurs="1" maxOccurs="unbounded"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>

    <xs:complexType name="manifestationConfig">
        <xs:sequence>
            <xs:element name="FolderPrefix" type="xs:string" minOccurs="1" maxOccurs="1"/>
            <xs:element name="TypeRef" type="xs:long" minOccurs="1" maxOccurs="1"/>
        </xs:sequence>
    </xs:complexType>

</xs:schema>
```
