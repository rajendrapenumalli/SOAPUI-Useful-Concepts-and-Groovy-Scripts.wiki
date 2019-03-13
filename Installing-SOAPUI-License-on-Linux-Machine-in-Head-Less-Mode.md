
* Download License Manager from Following Link: https://support.smartbear.com/downloads/readyapi/

### To Check Existing License
**raj@laptop-1:~/automation$ java -jar ready-api-license-manager-1.2.6.jar -i**
```
Please select the tool for which license info should be printed
1. SoapUI Pro
2. LoadUI Pro
3. Secure (if you have an old license)
4. ServiceV Pro
5. VirtServer
1
Licensed Module: SoapUI Pro
License Number: [2018-xx-xx 00:00:00] xxxx-1x-SBR-NL - SOxxxxxxxx-x[x
License Type: PROFESSIONAL (standard)
Issue Date: 02-Apr-xxxx
Expiration Date: 04-Apr-xxxx
```
### To Uninstall Existiong License
**raj@laptop-1:~/automation$ java -jar ready-api-license-manager-1.2.6.jar -x**

### To Install License

**raj@laptop-1:~/automation$ java -DlicenseFilePath=soapUI-license-Sxxxxxxxxxx-x-x.key -DfirstName=rajendra -DlastName=prasad -Demail=rpenumalli@xxxx.com -jar ready-api-license-manager-1.2.6.jar -c **

```
License has been installed successfully for SoapUI Pro!
Licensed Module: SoapUI Pro
License Number: [2018-04-02 00:00:00] xxxx-xx-xxx-xx - xxxxxxxxx-x [x]
License Type: PROFESSIONAL (standard)
Issue Date: 02-Apr-xxxx
Expiration Date: 04-Apr-xxxx
```