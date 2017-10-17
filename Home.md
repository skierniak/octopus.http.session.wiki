# What is it for?
A simple server side session mechanism, I needed it when working with the [grapevine rest library](https://github.com/sukona/Grapevine).

# How to use it?
Include source/library to your project. Use octopus.http.session namespace and start working with SessionManager class.
If you need help see source comments in SessionManager.cs and ISession.cs files.

# Howto use it with grapevine?
Add octopus.http.session.grapevine library to your project and use octopus.http.session.grapevine namespace. Next use context extension methods in your source code.

With grapewine, you can get a session from a context object using the GetSession() extension method ...

```c#
using Grapevine.Shared;
using Grapevine.Interfaces.Server;
using octopus.http.session;
using octopus.http.session.grapevine;
//...

class Program
{
	//...	
	static void Main(string[] args)
	{
		//...
		using (var server = new RestServer(settings))
		{
			server.Router.BeforeRouting += Router_BeforeRouting;
			//...
		}
	}
	
	//If no session exists for context, grant access to login page, other pages forbidden.
	private static void Router_BeforeRouting(IHttpContext context)
	{
		try
		{
			if (!Regex.Match(context.Request.RawUrl, Properties.Settings.Default.LoginUrlRegexPattern).Success)
			{
				return;
			}
			ISession session = context.GetSession();			
			if (session != null) 
			{                    
				return;
			}
			SendForbidden(context);	
		}
		catch (Exception ex)
		{
			//logger.Warn(ex, $"\tBefore routing excepton:{ex.Message}.\n\t{ex.StackTrace}.");                
			SendForbidden(context);
		}
	}

	private static void SendForbidden(IHttpContext context)
	{
		try
		{
			context.Response.StatusCode = HttpStatusCode.Forbidden;
			context.Response.SendResponse("Restricted area. Please log in.");
		}
		catch(Exception ex)
		{
			//logger.Warn(ex, $"\tForbidden send excepton:{ex.Message}.\n\t{ex.StackTrace}.");
		}
	}
}
```
... and CreateSession() extension method to create a session and automatically set the cookie. 
```c#
//...
[RestRoute(HttpMethod = HttpMethod.GET, PathInfo = "/login")]
public IHttpContext Login(IHttpContext context)
{

	string response = "Wrong login or password!";
	try
	{
		var username = context.Request.QueryString["username"];
		var password = context.Request.QueryString["password"];

		if (username != null && password != null)
		{
			bool credentials_ok = TestUserCredentials();
			if(credentials_ok)
			{
				var session = context.CreateSession();
				response = "Login success. You have a session cookie.";
			}
			
			context.Response.SendResponse(response);					
		}
	}
	catch (Exception ex)
	{
		//log.Error(ex, message: $"Exc Message: {ex.Message}");                
	}            
	return context;
}

public bool TestUserCredentials()
{
	//...
}
//...
```