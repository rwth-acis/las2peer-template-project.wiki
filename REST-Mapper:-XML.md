The XML files created by the RESTMapper have a simple structure, as defined by following XSD:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<schema xmlns="http://www.w3.org/2001/XMLSchema" xmlns:tns="RESTMapper/check" targetNamespace="RESTMapper/check" elementFormDefault="qualified">
    <element name="services" type="tns:servicesType"></element>

    <element name="service" type="tns:serviceType"></element>

    <complexType name="serviceType">
    	<sequence>
    		<element name="methods" type="tns:methodsType"
    			maxOccurs="unbounded" minOccurs="0">
    		</element>

    	</sequence>
    	<attribute name="consumes" type="string" use="optional"></attribute>
    	<attribute name="name" type="string" use="required"></attribute>
    	<attribute name="path" type="string" use="optional"></attribute>    	
    	<attribute name="produces" type="string" use="optional"></attribute>
    	<attribute name="version" type="string" use="required"></attribute>
    </complexType>

    <complexType name="servicesType">
    	<sequence>
    		<element ref="tns:service" maxOccurs="unbounded" minOccurs="0"></element>
    	</sequence>
    </complexType>

    <complexType name="methodsType">
    	<sequence>
    		<element name="method" type="tns:methodType" maxOccurs="unbounded" minOccurs="0"></element>
    	</sequence>
    </complexType>


    <complexType name="methodType">
    	<sequence>
    		<element name="parameters" type="tns:parametersType"></element>
    	</sequence>
    	<attribute name="httpMethod" type="tns:httpMethodType" use="required"></attribute>
    	<attribute name="type" type="string" use="required"></attribute>
    	<attribute name="path" type="string" use="optional"></attribute>
    	<attribute name="consumes" type="string" use="optional"></attribute>
    	<attribute name="produces" type="string" use="optional"></attribute>
    	<attribute name="name" type="string" use="required"></attribute>
    </complexType>

    <complexType name="parametersType">
    	<sequence>
    		<element name="parameter" type="tns:parameterType" maxOccurs="unbounded" minOccurs="0"></element>
    	</sequence>
    </complexType>

    <simpleType name="httpMethodType">
    	<restriction base="string">
    		<enumeration value="put"></enumeration>
    		<enumeration value="post"></enumeration>
    		<enumeration value="get"></enumeration>
    		<enumeration value="delete"></enumeration>
    	</restriction>
    </simpleType>

    <attribute name="NewAttribute" type="string"></attribute>


    <complexType name="parameterType">
    	<sequence></sequence>
    	<attribute name="annotation" type="tns:annotationType" use="optional"></attribute>
    	<attribute name="index" use="required">
    		<simpleType>
    			<restriction base="string">
    				<pattern value="\d+"></pattern>
    			</restriction>
    		</simpleType>
    	</attribute>
    	<attribute name="name" type="string" use="optional"></attribute>
    	<attribute name="type" type="string" use="required"></attribute>
    	<attribute name="default" type="string" use="optional"></attribute>
    </complexType>

    <simpleType name="annotationType">
    	<restriction base="string">
    		<enumeration value="header"></enumeration>
    		<enumeration value="headers"></enumeration>
    		<enumeration value="path"></enumeration>
    		<enumeration value="query"></enumeration>
    		<enumeration value="content"></enumeration>
    	</restriction>
    </simpleType>
</schema>
```

### Examples
The XML may look like this:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<service consumes="text/plain" name="i5.las2peer.restMapper.tools.ExampleClass" path="books/{id}" produces="text/plain" version="1.0">
  <methods>
    <method httpMethod="get" name="getPageCount" path="pages" type="int">
      <parameters>
        <parameter annotation="path" index="0" name="id" type="int"/>
      </parameters>
    </method>
    <method httpMethod="put" name="createNewBook" type="boolean">
      <parameters>
        <parameter annotation="path" index="0" name="id" type="int"/>
        <parameter annotation="header" default="" index="1" name="User-Agent" type="java.lang.String"/>
      </parameters>
    </method>
    <method consumes="audio/ogg,audio/mpeg" httpMethod="post" name="addAudioBookTrack" path="audiobooks/{audiobookname}" type="boolean">
      <parameters>
        <parameter annotation="path" index="0" name="id" type="int"/>
        <parameter annotation="path" index="1" name="audiobookname" type="java.lang.String"/>
        <parameter annotation="content" index="2" name="" type="java.lang.String"/>
      </parameters>
    </method>
    <method httpMethod="get" name="getAudioBookTrackMp4" path="audiobooks/{audiobookname}" produces="audio/mp4" type="java.lang.String">
      <parameters>
        <parameter annotation="path" index="0" name="id" type="int"/>
        <parameter annotation="path" index="1" name="audiobookname" type="java.lang.String"/>
      </parameters>
    </method>
    <method httpMethod="get" name="getPageContent" path="pages/{page}" type="java.lang.String">
      <parameters>
        <parameter annotation="path" index="0" name="id" type="int"/>
        <parameter annotation="path" index="1" name="page" type="int"/>
        <parameter annotation="query" default="false" index="2" name="fullpage" type="boolean"/>
      </parameters>
    </method>
    <method httpMethod="get" name="getAudioBookTrackOgg" path="audiobooks/{audiobookname}" produces="audio/ogg" type="java.lang.String">
      <parameters>
        <parameter annotation="path" index="0" name="id" type="int"/>
        <parameter annotation="path" index="1" name="audiobookname" type="java.lang.String"/>
      </parameters>
    </method>
    <method httpMethod="get" name="special" path="special" type="i5.las2peer.restMapper.HttpResponse">
      <parameters>
        <parameter annotation="path" index="0" name="id" type="int"/>
      </parameters>
    </method>
    <method httpMethod="delete" name="deleteBook" type="boolean">
      <parameters>
        <parameter annotation="path" index="0" name="id" type="int"/>
      </parameters>
    </method>
  </methods>
</service>

```
