					Unit Testing 

I] Unit Testing:
- By writing unit test it shows that your code actually works.
- In unit test you can easily find where it has failed and you can easily solve the bug.
- We use Karma & Jasmine framework for unit testing.
	1) Karma: Karma is a test automation tool for controlling execution of our tests. Karma needs a 	configuration file i.e karma.conf.js which is used set that which files should be loaded and what 	browser should be used for testing. Karma.conf.js is added to the root directory.

	2)Jasmine: It is used to write tests. It provides libraries. It ships with an HTML test runner that 	executes tests in the browser.

- Steps to install karma & jasmine
	1) npm install karma-jasmine --save-dev
	2) npm install jasmine-core --save-dev
	3) npm install -g karma-cli
	4) npm install –g karma karma-cli jasmine-core

- Jasmine functions that are used to write tests:
	1) describe – groups a number of related tests.
	2) beforeEach – executes a function before each test.
	3) it – executes a function to form  a test
	4) expect – identifies the result from the test
	5) toEqual – compares the result from the test to the expected value

Example: sample test case
describe('Sample Test', () => {
 it('true is true', () => expect(true).toBe(true));
});

import {AppComponent} from './app.component';

describe('AppComponent', () => {
 beforeEach(function() {
   this.app = new AppComponent();
 });

 it('should have hello property', function() {
   expect(this.app.hello).toBe('Hello, World!');
 });
});



Summary:
- Tests can’t be skipped. Test coverage is high since a test needs to be written before code is created.The tests document the requirements of the application.It forces you to plan what your code will do before writing it.Issues can be identified and resolved during the development of the application.It is easier to identify what tests need to be written
- There is also another approach called Test Driven Development. In TDD we first write test case ,it should fail, then related to that test case code is been written. This improves the design that we actually want.
1)Write a test
2)Run the test (it should fail)
3)Write code to satisfy the test, and test again (it should pass)
4)Refactor as necessary
- The testing is all about giving expectations and watching if the functions return the value as per the expectation.
