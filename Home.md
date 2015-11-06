#Welcome to the XrmSignature wiki!
This wiki will show you how to install and configure XrmSignature.

#Installation
_Currently XrmSignature is only available for CRM 2015 and Online, a future release will come for CRM 2011 and 2013._

Install the latest version for your CRM version from the [Releases page](https://github.com/BackToTheCrm/XrmSignature/releases).

#Configuration
1. First, from the **Customization Area** enable the **Notes** option on the entity you will add the XrmSignature component. _Be careful, once enabled the Notes option cannot be disabled._
2. Edit the form where you want to add the signature, add a new Web Resource\:
![WebResource configuration](https://raw.githubusercontent.com/wiki/BackToTheCrm/XrmSignature/WebResource configuration.png)
    * 1. Select the **WebResource** named *bttc_/Signature.html*
    * 2. Choose a **Name**, you can set what you want
    * 3. Same for the **Label**, type what you want
    * 4. In the **Custom Parameter** text area set, at least, the filename and subject parameter. For example\: `{ "filename":  "Signature.png", "subject": "Signature"}`
    * 5. Check the **Pass record object-type code and unique identifier as parameters** checkbox.

Check the [[Configuration page|Configuration]] for more info.

#Use
![WebResource configuration](https://raw.githubusercontent.com/wiki/BackToTheCrm/XrmSignature/SignaturePad.png)
* **Signature Area**\: Apply signature by clicking and draging your mouse around the area like in Paint. If you are on a touch screen, it works too !
* **Clear**\: Empty the Signature area. _Warning\: if no signature is applied then the note record will be deleted._
* **Save**\: Save the signature in a note record attached on the current record.