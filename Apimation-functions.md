Apimation function calls can be used anywhere data needs to be either generated either processed and apimation team is open to adding new function call features on request.

### Note:
* new function call requests should be directly addressed to support@apimation.com (usual time of request processing: 24 hours)
* function call description is given as regular expressions

# Data generation
**Description:**    
 
`\$genEmail\(\d*\)` - generate email string, length as argument    
`\$genString\(\d*\)` - generate string, length as argument       
`\$genStringFromSubset\((\d+),\s*(.*?)\)` - generate string from subset of characters     
`\$genUUID4\(\)` - generate UUID version 4        

**Example:**
```yaml
$genEmail(10)
$genString(30)
$genStringFromSubset(10,abcdef)
$genUUID4()
```


# Data manipulation     
**Description:**    

`\$epochTimeInSeconds\(\)` - return current time in Unix, epoch format (in seconds) 
     
`\$dateToEpoch\((.*?)\)` - convert date to epoch, date string as argument    

`\$jwtValidate\(([\w$]*?)[,\)]([\w$]*)\)*` - JWT (jason web token) validation 
      
`\$len\((.*?)\)` - return length of a json array saved in apimation variable

`\$replace\((.*?),(.*?),(.*?)\)` - replace substring in content with desired substitution

`\$unescapeHtml\((.*?)\)` - unescape HTML characters from content     

**Example:**   
```yaml
$epochTimeInSeconds()
$dateToEpoch(2006-01-02T15:04:05.000Z)
$jwtValidate($jwtString, $hmacSecretString)
$len($jsonList)
$replace(Men are from Mars, Men, Women) -> Women are from Mars
$unescapeHtml(&lt;html&gt;&lt;/html&gt;) -> <html></html>
```
# Request specific data manipulation        
**Description:**    

`\$generateHMACFromRequest\(([\w$]*?)[,\)]([\w$]*?)[,\)]([\w$]*?)[,\)]([\w$]*)\)*` - generate hash-based message authentication code (HMAC)

**Example:**       
```yaml
$generateHMACFromRequest(algorithm, encoding, key, nonce)
```

[Back to top](Apimation-functions/_edit#note)