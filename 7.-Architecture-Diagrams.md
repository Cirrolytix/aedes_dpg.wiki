### Application Framework

Solutions are built with a model-view-controller paradigm, which 
isolate application functionality into self-contained components:

![](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a877d117-bc98-49a4-aa6e-14af0053abc7/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a877d117-bc98-49a4-aa6e-14af0053abc7/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a877d117-bc98-49a4-aa6e-14af0053abc7/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a877d117-bc98-49a4-aa6e-14af0053abc7/Untitled.png)

- Models - are back-end components that access data stores and returns data for the use of the application
- Views - are front-end components that describe the interfaces that allow users to interact with the application
- Controller - selects the appropriate view for user interaction and
also transforms user interaction into triggers for models to provide or
input data

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4f0e9c2e-b8e7-4269-815a-42047786bf5b/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4f0e9c2e-b8e7-4269-815a-42047786bf5b/Untitled.png)

Two modes of execution include:

- Front controller (index) calls the respective view (html) and controller (js) calls the model (php) which accesses the database.
- Main view (index) is altered by the controller (js) through the model (php) which accesses the database.