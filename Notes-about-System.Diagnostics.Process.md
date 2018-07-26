System.Diagnostics.Process is not vulnerable to code execution even when the parameters variable is not sanitized because shell characters are not interpreted internally. 
[System.Diagnostics.Process safe from code execution](https://youtu.be/Dt7VwWIHTLo)

The only way you can make this function vulnerable is by setting the StartInfo.FileName value to 'cmd.exe':
[Code execution in System.Diagnostics.Process](https://youtu.be/ObbQGxnoCLk)