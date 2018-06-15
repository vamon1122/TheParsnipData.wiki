USE THIS 'USING'

`using UacApi;`


THEN GIVE THE PAGE A PRIVATE MEMBER CALLED MYACCOUNT

`private Account MyAccount;`

FINALLY, PUT THIS CODE IN "Page_Load". REPLACE "YourPage.aspx" WITH YOUR PAGE NAME

`
MyAccount = new Account();
if (!MyAccount.LogIn())
{
    Response.Redirect("LogInBarrier.aspx?url=YourPage.aspx");
}
`