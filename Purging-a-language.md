When you remove or want to remove a language from the context and list of supported languages the problem is, that the content remain and unnecessary clogs your storage base. The solution for this is to purge all language properties.
You can do it now, via an URL in the CMS. The URL is not available from the menu, to prevent accidental execution, but you can call it directly via 
```
http(s)://host:port/cms/asgPurgeLanguage?language=<language>
```
 