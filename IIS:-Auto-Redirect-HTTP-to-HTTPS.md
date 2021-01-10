# IIS Auto Redirection from HTTP to HTTPS

1. [Download](https://www.iis.net/downloads/microsoft/url-rewrite) and install the URL Rewrite module.
3. Open **IIS Manager**, toggle **Sites**, select the website and double-click **URL Rewrite** under **_IIS section_**.
3. Click **Add Rule(s)** in the right-side menu.
4. Select **Blank Rule** in the **Inbound rules** section, then press OK.
5. Enter **Name** `"Auto-redirect HTTP to HTTPS"`.
6. In the **Match URL** section:
- Select `'Matches the Pattern'` in the **Requested URL** drop-down menu.
- Select `'Regular Expressions'` in the **Using** drop-down menu.
- Enter the following **Pattern**: `(.*)`
- Check the **Ignore case** checkbox.

7. In the **Conditions** section, select `Match All` under the **Logical Grouping** drop-down menu and press **Add**.

**_In the prompted window:_**
- Enter `{HTTPS}` as a **Condition input**.
- Select `Matches the Pattern` from the drop-down menu.
- Enter `^OFF$` as a **Pattern**.
- Press **OK**.

8. In the **Action** section, select `Redirect` as the **Action type** and specify the following for **Redirect URL:** `https://{HTTP_HOST}{REQUEST_URI}`
9. Uncheck the **Append query string** checkbox.
10. Select the **Redirection Type** of your choice.

> NOTE: There are 4 redirect types of the redirect rule that can be selected in that menu:
> - Permanent (301) – preferable type in this case, which tells clients that the content of the site is permanently moved to the HTTPS version. Good for SEO, as it brings all the traffic to your HTTPS website making a positive effect on its ranking in search engines.
> - Found (302) – should be used only if you moved the content of certain pages to a new place *temporarily*. This way the SEO traffic goes in favour of the previous content’s location. This option is generally not recommended for a HTTP/HTTPS redirect.
> - See Other (303) – specific redirect type for GET requests. Not recommended for HTTP/HTTPS.
> - Temporary (307) – HTTP/1.1 successor of 302 redirect type. Not recommended for HTTP/HTTPS.

> OPTION 2: Specify the Redirect Rule as https://{HTTP_HOST}/{R:1} and check the Append query string box. The Action type is also to be set as Redirect.

11. Click on **Apply** on the right side of the **Actions** menu.