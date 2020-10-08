Welcome to the com.castsoftware.uc.gwt.blackboxes wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file defining additional input methods not covered by the standard configuration. This extension provides a partial coverage for various methods of GWT (Google Web Toolkit).

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application to analyses uses GWT (Google Web Toolkit) for its presentation layer. Some methods have to be considered as tainted input, and you want to enable User input check Data flow analyzer with accurate results for the dataflow-computed quality rules.
Please note these definitions are now integrated in AIP Core definitions, since AIP 8.3.27.   
See [RNs 8.3.27](https://doc.castsoftware.com/display/DOC83/Changes+or+new+features+-+8.3.27#Changesornewfeatures-8.3.27-UserInputSecurity).   
So usage of this extension should be limited to AIP releases below 8.3.27.    

How can one notice such a configuration is required ?     
In case of Maven project files, the following dependency is found in pom.xml:    
```xml
<dependency>    
  <groupId>com.google.gwt</groupId>    
  <artifactId>gwt-user</artifactId>    
  <version>2.6.0</version>
  <scope>provided</scope> 
</dependency>
<dependency>
    <groupId>com.google.gwt</groupId>
    <artifactId>gwt-servlet</artifactId>
    <version>2.9.0</version>
    <scope>runtime</scope>
</dependency>
``` 

Inside the Java source code, the following import are made:    
```java
import com.google.gwt.user.client.ui.ListBox;
import com.google.gwt.user.client.ui.RichTextArea;
``` 


**List of supported libraries and classes** (partial support) for the last release :    

| Library name             | class package name                        | promoted in AIP since V. |
| -------------------------|:----------------------------------------- |:----------------------- |
| Google Web Toolkit       |com.google.gwt.dom.client.InputElement     | not yet defined  |      
| Google Web Toolkit       |com.google.gwt.user.client.ui.ListBox      | not yet defined  |    
| Google Web Toolkit       |com.google.gwt.user.client.ui.RichTextArea | not yet defined  |    
| Google Web Toolkit       |com.google.gwt.user.client.ui.SuggestBox   | not yet defined  |    
| Google Web Toolkit       |com.google.gwt.user.client.ui.TextBoxBase  | not yet defined  |    
| Google Web Toolkit       |com.google.gwt.user.client.ui.ValueBoxBase | not yet defined  |    
| Google Web Toolkit       |com.google.gwt.user.datepicker.client.DateBox  | not yet defined  |    

**Upside** (not yet implemented)

| Library name             | class package name                        | status                  |
| -------------------------|:----------------------------------------- |:----------------------- |
| Google Web Toolkit       | other classes                             | not yet defined  |         
   
and more to come as soon as reported by observation in the field and systematic researches


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`XXXXXXXXXXXXXX_2.1.0`** (version will vary) has been loaded correctly as follow:              


TOBE copied from first log....



<a name="expect"></a>
# What results can you expect?

Flaw search for Dataflow quality rules will be improved, thanks to new tainted input definitions.

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements
* Main limitation is related to the partial coverage : only few classes / methods are covered.    

## Release Notes

## Version 2.1.0 Release Notes
* Initial publication from old blackbox file published internally in Dataflow Configurations.
* Defines 9 input methods for 7 classes. (the collections have been removed).

## Version 2.1.1 Release Notes
* 





