The `nstruts.actions.CustomConfigurationPlugIn` plugIn class enables the support of the custom attributes to declare Actions, Forwards and Form-Objects.
Configuration

To configure this plug-in we have to put, within `nstruts.config`, the folowing configuration
```xml
<plug-in type="nstruts.actions.CustomConfigurationPlugIn,nstruts">
  <set-property property="AssemblyName" value="[assembly name]"/>
</plug-in>
```
AssemblyName parameter

It defines the assembly where the plugin will scan to find custom attributes.