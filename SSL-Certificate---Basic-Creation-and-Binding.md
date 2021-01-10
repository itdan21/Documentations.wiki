# Basic Creation and Binding SSL Certificates

**Note:** We are using [PKISharp](https://github.com/PKISharp/win-acme/releases) for creating SSL Certificates issued by _Let's Encrypt_.

### Creating SSL Certificate
1. Open CMD/Terminal and navigate to _letsencrypt_ directory where the 'wacs.exe' is located.
1. Execute `.\wacs.exe` command.
1. Choose `'N'` = _Create new certificate (simple for IIS)_.
1. Choose `'1'` = _Single binding of an IIS website_.
1. Select the target **dns' number** to bind the SSL Certifacate.

### Binding Certificate into IIS Site
1. Open **IIS Manager**, toggle **Sites** and go to site's **Bindings**.
1. **Add binding:**
* Type: https
* Port: 443
* IP Address: *