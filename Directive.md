Topic: Directive

	Difference between directive and components
Directive:
1)	Directives allow you to attach behavior to elements in the DOM.
2)	directives are split into the following 3 categories: 
•	Attribute
•	Structural 
•	And Component. 
Components: 
1)	Components are the specific type of directive that allows us to utilize web component functionality - encapsulated, reusable elements available throughout our application.

	Types of Directive : 
Attribute Directive:
1)	Attribute directives modifies the appearance or behavior of an element. 
2)	Built-in attribute directives that ship with Angular 2 are 
•	ngStyle :
 It modifies a component or element's style attribute
•	ngClass :
It changes the class attribute that is bound to the component or element
3)	Example: -https://gist.github.com/jesikawaghela/eed2b7465a3f7aacfcb5c8954238e032

Structural Directive:
1)	Structural directives change the layout of the DOM
2)	Three types of structural directive : - 
•	ngIf
•	ngFor:
1)	The NgFor directive is a way of repeating a template by using each item of an iterable as that template's context.
2)	We can use trackBy function to track items in the list.
•	ngSwitch : 
1)	ngSwitch is actually comprised of two directives, an attribute directive and a structural directive. It's very similar to a switch statement
3)	example :- https://gist.github.com/jesikawaghela/74d098f6047273c9fd72c3438a7d837a



Custom Directive:
1)	create a new directive using ng g directive blueColor
2)	import directive into app.module.ts and in its declaration
3)	Selector of directive is used as an attribute.
4)	Import elementRef into directive to get elements
5)	Example: https://gist.github.com/jesikawaghela/d26d021a31933830fb71c088d7a2e5e5

	Conclusion:

1)	Angular components are large part of directives with templates.
2)	Angular components are a subset of directives. Unlike directives, components always have a template and only one component can be instantiated per an element in a template.
3)	Directives defines functionality, mostly to manipulate the html DOM, it doesn’t define any UI. You attach directive to an existing view or template. On the other hand, components define view or template as well the logic to manipulate the template.


