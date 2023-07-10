## 3.0.0  (July ???, 2023)
  - Upgrade to Spring 6 and Java 17

## 2.0.0  (March 21, 2018)
  - Upgrade to Spring 5 and Java 8

## 1.0.10 (August 6, 2016)
  - Add support for [hasMany](http://docs.sencha.com/extjs/6.0.2-classic/Ext.data.Model.html#cfg-hasMany) 


## 1.0.9 (March 19, 2016)
  - Let name pass through in hasOne


## 1.0.8 (August 27, 2015)
  - [Issue 29](https://github.com/ralscha/extclassgenerator/issues/29): Sort model properties picked up from methods annotations
  
  - Support for [allDataOptions](https://docs.sencha.com/extjs/6.0/6.0.0-classic/#!/api/Ext.data.writer.Writer-cfg-allDataOptions) and [partialDataOptions](https://docs.sencha.com/extjs/6.0/6.0.0-classic/#!/api/Ext.data.writer.Writer-cfg-partialDataOptions) (introduced with Ext JS 5) 
```  
  Ext.define('User', {
    extend: 'Ext.data.Model',
    fields: [...],
    proxy: {
        type: 'direct',
        directFn: 'read',
        writer: {
            type: 'json',
            allDataOptions: {
                persist: true,
                associated: true
            },
            partialDataOptions: {
                changes: false, 
                critical: true,
                associated: true
            }
        }
    }
});
```  

## 1.0.7 (August 20, 2015)
  - [Issue 28](https://github.com/ralscha/extclassgenerator/issues/28): Added support for @ModelField annotation on methods 

  - [Issue 24](https://github.com/ralscha/extclassgenerator/issues/24): Add range validator when output format is Ext JS 5 and validation is set to built-in.
Range validation is built-in Ext JS 5.  


## 1.0.6 (August 5, 2015)
  - Add option for configuring the line ending that is used for writing the model files (CRLF, LF or SYSTEM)

    
 
## 1.0.5 (July 19, 2014)
  - [Issue 9](https://github.com/ralscha/extclassgenerator/issues/9): Add requires for Ext.data.proxy.Direct if model contains a proxy config

  - [Issue 12](https://github.com/ralscha/extclassgenerator/issues/12): Added _clientIdProperty_ property to @Model

  - [Issue 13](https://github.com/ralscha/extclassgenerator/issues/13): Added _depends_ property to @ModelField

  - [Issue 14](https://github.com/ralscha/extclassgenerator/issues/14): Added _identifier_ property to @Model

  - [Issue 15](https://github.com/ralscha/extclassgenerator/issues/15): New annotations for idProperty (@ModelId), versionProperty (@ModelVersion) and clientIdProperty (@ModelClientId)

  - [Issue 16](https://github.com/ralscha/extclassgenerator/issues/16): Added _reference_ property to @ModelField

  - [Issue 17](https://github.com/ralscha/extclassgenerator/issues/17): Added _extend_ property to @Model
  
  - [Issue 18](https://github.com/ralscha/extclassgenerator/issues/18): Added _allowNull_ property to @ModelField. Same behaviour as _useNull_. 
  
  - [Issue 19](https://github.com/ralscha/extclassgenerator/issues/19): Support a way to set the model field type to 'auto' even it's a known type
  
  - [Issue 20](https://github.com/ralscha/extclassgenerator/issues/20): Added _unique_  property to @ModelField
  
  - [Issue 21](https://github.com/ralscha/extclassgenerator/issues/21): Added _allowBlank_  property to @ModelField
  
  - [Issue 22](https://github.com/ralscha/extclassgenerator/issues/22): Write _integer_ instead of int and _number_ instead of float for the Ext JS 5 output
  
  - [Issue 23](https://github.com/ralscha/extclassgenerator/issues/23): Write _autodetectTypes_ property to @Model
  
  - Added _reader_ to @Model
  

## 1.0.4 (June 28, 2014)
  - [Issue 6](https://github.com/ralscha/extclassgenerator/issues/6): Support for new validator syntax introduced with Ext JS 5
  - [Issue 7](https://github.com/ralscha/extclassgenerator/issues/7): Add support for _critical_ (new field config option introduced with extjs5)
  - [Issue 8](https://github.com/ralscha/extclassgenerator/issues/8): Add support for new field config option _calculate_
  - [Issue 9](https://github.com/ralscha/extclassgenerator/issues/9): Add attribute _writeAllFields_
  - [Issue 10](https://github.com/ralscha/extclassgenerator/issues/10): Add support for _versionProperty_ config option
  - [Issue 11](https://github.com/ralscha/extclassgenerator/issues/11): Add requires for validators (Ext JS 5)
  
## 1.0.3 (May 31, 2014)
  - Add new annotation @ModelValidation 
  
## 1.0.2 (March 23, 2014)
  - Support for @ModelAssociation and @ModelField annotations on type (class)

## 1.0.1 (February 24, 2014)
  - [Issue 1](https://github.com/ralscha/extclassgenerator/issues/1): Create model classes from interfaces 
  - Add support for setting writer in proxy object (writer attribute in @Model annotation)
  
## 1.0.0 (December 13, 2013)
  - Initial release
  - Code extracted from [ralscha/extdirectspring 1.3.9](https://github.com/ralscha/extdirectspring/releases/tag/extdirectspring-1.3.9)
  - Package renamed from _ch.ralscha.extdirectspring.generator_ to _ch.rasc.extclassgenerator_
  - No other code changes
