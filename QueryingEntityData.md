# QueryingEntityData

## The Item object model

Data is organized in Items in a tree-like structure under classifying contexts (known as Clusters). Each leaf is an instance of the interface [[C2KLocalObject]]. The first level organizes the objects by their type (Property, Workflow, Event etc), and below this some types have a further substructure.

See [[ClusterStorage]]

Item and Agent data can be accessed through client proxy objects or directly from ClusterStorage through the TransactionManager. Proxies can be created from a [[Path]] object, using the [[EntityProxyManager]] singleton in the [[Gateway]].

To explore this data, the EntityProxy.getContents method may be used, or the TransactionManager.getClusterContents may be queried directly. Objects may be retrieved from the proxy using the EntityProxy.getObject method, from storage with TransactionManager.get, or using the underlying direct queryData method of the Item which returns on the XML marshalled forms of the objects from the server.

Client processes should be and usually are restricted to read-only access to ClusterStorage providers, so may not write directly. All writing is done through Activity execution. Normal domain activity execution will result in a new Event and a change of state in the Item lifecycle. When required, Outcomes and Viewpoints will be written too. All other manipulations of Item data is achieved through the [[PredefinedStep]]s - special Activities that run extra logic in the server when they are executed. No other direct manipulation is possible, so all client actions are traced.

	e.g. Getting every property of an Item:

	// resolve the path
	DomainPath path= new DomainPath("/desc/dev/ScriptFactory");
	// get the item proxy
	ItemProxy proxy = (ItemProxy)Gateway.getProxyManager().getProxy(path);
	// get the contents of the 'Property' cluster
	String[] propNames = proxy.getContents(ClusterStorage.PROPERTY);
	for (String propName: propNames) {
		String propVal = proxy.getProperty(propName);
		System.out.println("Property "+propName+" is "+propVal);
	}

## The Proxy API

Proxies are client-side representation of Items and Agent. They manage caching, subscriptions, essential client-side functionality and are intended to be the core of the CRISTAL Client API. Activity Scripts have their relevant Agent and Item proxies already set in their environment when they run, so along with the Job they are the primary entry point of the API. Agent proxies run those scripts as they execute Jobs. As the API has developed, convenience methods have been added to the proxy objects that do not directly reflect the functionality of the Agent and Item objects, but provide useful shortcuts for things Agents and Items need to do.

Proxies provide:
* Data browsing and retrieval. Caching of objects that automatically expires when changes are made on the server.
* Querying of Item lifecycles for Jobs on demand.
* Execution API for Jobs, validating outcomes and executing activity scripts.
* Convenience methods for locating other Items and Castor XML marshalling and unmarshalling of events.

See [[Proxies]] for more details of the proxy API.

## Proxy Subscription

Proxies also provide Publish/subscribe functionality to automatically load and push data and subsequent changes, focused on a specific subtree of an Item or Agent. Automatic Agents such as usercode processes subscribe to their own Joblist clusters, so automatically receive new Jobs that are assigned to them. Interested classes must implement the EntityProxyObserver interface, and subscribe to the proxy with a MemberSubscription object detailing the subscription. Then they will receive new objects through a callback mechanism.

### Preload

MemberSubscriptions are configured with a preload flag which indicates whether the proxy should first push all existing objects of interest to the EntityProxyObserver before waiting to push updated objects. This preload occurs in a separate thread to that which created the subscription.

e.g. to load all properties and subscribe to all Property changes in an Item

	// resolve the path
	DomainPath path= new DomainPath("/desc/dev/ScriptFactory");
	// get the item proxy
	ItemProxy proxy = (ItemProxy)Gateway.getProxyManager().getProxy(path);
	proxy.subscribe(new MemberSubscription<Property>(this, ClusterStorage.PROPERTY, true));

	..

	public void add(Property prop) {
		//process new or updated property
	}

	public void remove(String id) {
		//process removed property
	}
