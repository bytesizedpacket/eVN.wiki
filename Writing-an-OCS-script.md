OCS scripts are defined in the <ocs-data> HTML tag, which can be used in two ways:

**Inline script:**
```
<ocs-data>
  [OCS Script goes here]
</ocs-data>
```
Using the inline method is only recommended for testing purposes.
A full script should be stored in the 'src' attribute:
```
<ocs-data src="files/myscript.ocs"></ocs-data>
```
And then store your OCS script in files/myscript.ocs.

An OCS script must be a valid JSON object.
You can check if your JSON has syntax errors [here](http://jsonlint.com/).