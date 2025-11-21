```
# Set the registry path for SCHANNEL protocols and cipher suites
$protocolsKey = "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols"
$regPathCipher = "HKLM:\SOFTWARE\Microsoft\IIS\CipherSuites"

# Enable TLS 1.2 and TLS 1.3
# (TLS 1.3 is supported in Windows Server 2016 and later)
$protocols = @("TLS 1.2", "TLS 1.3")
foreach ($protocol in $protocols) {
    if (-not (Test-Path "$protocolsKey\$protocol")) {
        New-Item -Path "$protocolsKey\$protocol" -Force
    }
    New-ItemProperty -Path "$protocolsKey\$protocol" -Name "Enabled" -Value 1 -PropertyType DWord -Force
    New-ItemProperty -Path "$protocolsKey\$protocol" -Name "DisabledByDefault" -Value 0 -PropertyType DWord -Force
}

# Disable SSL 2.0, SSL 3.0, and TLS 1.0/1.1 (Old protocols should be disabled for security)
$legacyProtocols = @("SSL 2.0", "SSL 3.0", "TLS 1.0", "TLS 1.1")
foreach ($protocol in $legacyProtocols) {
    Remove-Item -Path "$protocolsKey\$protocol" -Recurse -Force -ErrorAction SilentlyContinue
}

# Define the desired cipher suites (AES 128, AES 256, 3DES, SHA256, SHA384, SHA512, Diffie-Hellman, PKCS, ECDH)
$cipherSuites = @(
    # AES cipher suites (GCM and CBC)
    "TLS_AES_128_GCM_SHA256", "TLS_AES_256_GCM_SHA384",
    "TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256", "TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384",
    "TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256", "TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384",
    "TLS_RSA_WITH_AES_128_GCM_SHA256", "TLS_RSA_WITH_AES_256_GCM_SHA384",

    # AES CBC cipher suites
    "TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256", "TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384",
    "TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256", "TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384",
    "TLS_RSA_WITH_AES_128_CBC_SHA256", "TLS_RSA_WITH_AES_256_CBC_SHA384",
    
    # Triple DES (168 bit)
    "TLS_RSA_WITH_3DES_EDE_CBC_SHA", "TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA", "TLS_ECDHE_ECDSA_WITH_3DES_EDE_CBC_SHA",

    # Diffie-Hellman (DHE) key exchange
    "TLS_DHE_RSA_WITH_AES_128_GCM_SHA256", "TLS_DHE_RSA_WITH_AES_256_GCM_SHA384",
    "TLS_DHE_RSA_WITH_AES_128_CBC_SHA256", "TLS_DHE_RSA_WITH_AES_256_CBC_SHA256",
    
    # ECDH key exchange
    "TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256", "TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384",
    "TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256", "TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384",

    # PKCS suites
    "TLS_RSA_WITH_AES_128_GCM_SHA256", "TLS_RSA_WITH_AES_256_GCM_SHA384",
    "TLS_RSA_WITH_AES_128_CBC_SHA256", "TLS_RSA_WITH_AES_256_CBC_SHA384"
)

# Set the desired cipher suites in the registry
Set-ItemProperty -Path $regPathCipher -Name "CipherList" -Value $cipherSuites -Force

# Apply changes (Restart might be needed)
Write-Host "Cipher suites and protocols updated. Please restart the system or service to apply changes."

```
### Verify the cipher suites:
```
Get-TlsCipherSuite | Format-Wide
```