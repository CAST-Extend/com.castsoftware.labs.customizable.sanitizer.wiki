Welcome to the com.castsoftware.labs.customizable.sanitizer wiki!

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
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a series of semple blackbox files defining `sanitization methods` for your custom validation / sanitization methods.  


<a name="situation"></a>
# In what situation should you install this extension?
When use AIP 8.3.16 or above, and you want to enable User input check Data flow analyzer with accurate results for the rules computed by this Security Analyzer. If your .net or JEE application uses custom validation / sanitization methods that you trust, you want to define them, so that the analyzer take them into account (to stop the flow) and consider the tainted input as cleansed / neutralized.    


How can one notice such a configuration is required ?
* In the Dashboard, at the end of the analysis      
When a violation for the rule **Avoid cross-site scripting (persistent)** or other shows a flow stack comprising call to your custom sanitization method to neutralize the tainted input.        You would like define the later so that the violation is cleared out.   

* In the SecurityAnalyzer log     
For instance, the log could reveal custom sanitization methods used by the application, but not defined.     
The section to look for is starting with the message:    

2020-05-16 12:15:20,442 INFO  SecurityAnalyzer.BlackboxDynamic BlackboxInputsAndTargets **Method without neither implementation nor definition:**


 
<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.15** till 8.3.42 and above. 
Note: 8.3.15 introduces the selective sanitization mechanism: when prefixed by a metric_id, the sanitization blackbox stops the flow only for flaw searches associated to this metric_id, the other flaw searches are not affected.    
See [8.3.15 RNs.](https://doc.castsoftware.com/display/AIPCORE/Release+Notes++-+8.3.15#ReleaseNotes8.3.15-UserInputSecurity).  

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.   
However, you have to edit the blackbox files to adapt the default dummy class name and method signature to your actual custom sanitization methods.   

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [DOC83](https://doc.castsoftware.com/display/DOC83/User+Input+Security+-+Detailed+onboarding+process+instructions)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [DOC83](https://doc.castsoftware.com/display/DOC83/User+Input+Security+-+Detailed+onboarding+process+instructions)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the active custom blackbox file named **`QR8410-xxxxxxxxxxxxxxx_1.0.0`** (version will vary) has been loaded correctly as follow:              

2020-05-23 02:29:49,611 INFO  CastIL.Application AddBlackbox **Adding blackbox** C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.labs.XXXXXXXXXXXXXXXXXXX.1.0.0\configuration\blackboxes\QR8410-xxxxxxxxxxxxxxxxx.blackbox.xml    
2020-05-23 02:29:49,613 INFO  CastIL.Blackboxes.BlackBoxHelper Validate **Validating QR8410-XXXXXXXXXXXXXXXXXX_1.0.0**

No other message is displayed when DataflowRunner loads such blackbox file defining sanitization methods.     


<a name="expect"></a>
# What results can you expect?

For JEE or .Net applications using custom sanitization methods, the results in Dashboard will be more accurate (flow path using sanitization will be filtered out).

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- limited set of injection flaws are covered.    
- no GUI for the customization    

<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Initial publication
* Provides 6 samples blackbox files for XSS (3 rules), File Path manipulation, Http Response splitting and more, to be edited to fit the custom requirements.   

## Version 1.1.0 Release Notes
*  Removes QR8410-for_persisted_XSS.blackbox and QR8482-for_XSS_through_API_request.blackbox because they are already managed by QR8408-for_reflected_XSS.blackbox.    
* Added QR8044-for_Log_Forging.blackbox.xml for Log forging and associate QRs. This does not cover Debug Forging.

## Version 1.2.0 Release Notes
* Added QR7746-for_LDAP_Injection.blackbox.xml for LDAP injection. Ready for use for MS AntiXSS release 4.2.x 