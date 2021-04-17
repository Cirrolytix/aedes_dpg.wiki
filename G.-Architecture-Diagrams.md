### Application Framework

Solutions are built with a model-view-controller paradigm, which isolate application functionality into self-contained components:

![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Best%20Practices%20and%20Standards/1.png)

- Models - are back-end components that access data stores and returns data for the use of the application
- Views - are front-end components that describe the interfaces that allow users to interact with the application
- Controller - selects the appropriate view for user interaction and
also transforms user interaction into triggers for models to provide or
input data

![](https://github.com/Cirrolytix/aedes_dpg/blob/main/images/Best%20Practices%20and%20Standards/2.png)

Two modes of execution include:

- Front controller (index) calls the respective view (html) and controller (js) calls the model (php) which accesses the database.
- Main view (index) is altered by the controller (js) through the model (php) which accesses the database.