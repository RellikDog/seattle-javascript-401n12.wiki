100 level status codes = informational messages
i.e. these are basically console.logs() 

200 level status codes = indicate successful request
e.g. 200 is most common- returned with a successful get request.

300 level status codes = Alerts about being redirected
e.g. if a sites url is undergoing maintenance a 303 error will redirect to the temporary site.

400 = client errors
e.g a 404 error occurs when you make a request to a URL that doesn't exist.

500 = server errors
e.g. 501 error indicates that the server exists and is responding but isn't set up to do what it was asked.