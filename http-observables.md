Topic : Angular 2 Observables
	Learning
•	Rxjs:- Reactive extensions for javascript an external library to work with observables

•	Observable

1)	A sequence of items that arrive async over time
2)	to fetch data from server 
3)	With http calls it always a single item that is a single reponse
4)	Observable is nothing but a single response of http call
5)	Observable may not be in desired format when received from server, map observable into json format
6)	We only provide data to those who have subscribed for it 
7)	The forEach pattern is useful for a sequence of events you only expect to happen once.
8)	we can raise an error on the observables
9)	 use the function reserved for handling errors in our subscribe 
10)	We can unsubscribe from an Observable
 

•	Steps: http mechanism

1)	make http get call from service
2)	receive the observable and map it to an json format
3)	subscribe to the observable from the component that require this data
4)	assign that data to local variable in the view


 
•	Fetch data using http:

1)	import http into our main component
2)	then inject http as an dependency into the service 
3)	use get instead of hard coded data in services
example:-
getEmployees(){
return this._http.get()
}
4)	get takes url parameters
5)	map is an operator that takes an response and map it into jason format
example:-
getEmployees(){
return this._http.get()
.map((response: Response) => response.json());
6)	then we need to subscribe in component where we want to use this data
7)	subscribe will take an array
example:-
LocalArray = [] ;
this._service.function()
.subscribe(responseData => this.LocalArray = responseData)


The forEach pattern is useful for a sequence of events you only expect to happen once.
 we can raise an error on the
