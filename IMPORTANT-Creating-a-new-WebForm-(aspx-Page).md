USE THIS 'USING'

`using UacApi;`

GIVE THE PAGE A PRIVATE MEMBER CALLED MYACCOUNT

`private Account MyAccount;`

PUT THIS CODE IN Page_Load

`
MyAccount = new Account();
if (!MyAccount.LogIn())
{
    Response.Redirect("LogInBarrier.aspx?url=Home.aspx");
}
`