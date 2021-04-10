### Application Framework

Solutions are built with a model-view-controller paradigm, which isolate application functionality into self-contained components:

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a877d117-bc98-49a4-aa6e-14af0053abc7/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210410%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210410T102927Z&X-Amz-Expires=86400&X-Amz-Signature=0f86b6072f4c014093c8e6b6b820b12e80df35adfc0dd7fd9cd6fea030df1cb4&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

- Models - are back-end components that access data stores and returns data for the use of the application
- Views - are front-end components that describe the interfaces that allow users to interact with the application
- Controller - selects the appropriate view for user interaction and
also transforms user interaction into triggers for models to provide or
input data

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/4f0e9c2e-b8e7-4269-815a-42047786bf5b/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210410%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210410T102950Z&X-Amz-Expires=86400&X-Amz-Signature=8c6e50ed814f6ad0d3d877badc738adac19ef75f9c9ba03fc981ce4b8573da4a&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

Two modes of execution include:

- Front controller (index) calls the respective view (html) and controller (js) calls the model (php) which accesses the database.
- Main view (index) is altered by the controller (js) through the model (php) which accesses the database.