There will be one main network people can connect to to initiate, then everything else can be looked up via naming service directly on the mainnet. 

URLs:

* mainnet: epic://main/NAMESPACE/PATH, epic:/NAMESPACE/PATH
* others: epic://somesidename/NAMESPACE/PATH -> somesidename will be looked up on main and return data with "host" field.
* can also use regular DNS: epic://something.com/NAMESPACE/PATH
