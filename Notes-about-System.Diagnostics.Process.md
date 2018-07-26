System.Diagnostics.Process is not vulnerable to code execution even when the parameters variable is not sanitized because shell characters are not interpreted internally. 

The only way you can make this function vulnerable is by setting the StartInfo.FileName value to 'cmd.exe':
