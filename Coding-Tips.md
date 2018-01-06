## Release build errors

### Cause only on release build for codes creating an instance of `OnClickListener` in the event handler of `OnClickListener` duplicatively.

I fixed the problem in the following pull request.

https://github.com/ttvnp/ttj-asset-android-client/pull/79/files

I'm not sure what's the clear cause for this error, but it might be by the following?

https://www.guardsquare.com/en/proguard/manual/troubleshooting#duplicateclass

```
Note: duplicate definition of program/library class
Your program jars or library jars contain multiple definitions of the listed classes. ProGuard continues processing as usual, only considering the first definitions. The warning may be an indication of some problem though, so it's advisable to remove the duplicates. A convenient way to do so is by specifying filters on the input jars or library jars. You can switch off these notes by specifying the -dontnote option.

 The standard Android build process automatically specifies the input jars for you. There may not be an easy way to filter them to remove these notes. You could remove the duplicate classes manually from your libraries. You should never explicitly specify the input jars yourself (with -injars or -libraryjars), since you'll then get duplicate definitions. You should also not add libraries to your application that are already part of the Android run-time (notably org.w3c.dom, org.xml.sax, org.xmlpull.v1, org.apache.commons.logging.Log, org.apache.http, and org.json). They are possibly inconsistent, and the run-time libraries would get precedence anyway.
```
