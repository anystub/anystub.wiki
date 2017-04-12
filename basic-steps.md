# Intro:
* Real system, external system, upstream. In the application it reflects as a component in your application that communicates with external system to obtain data. Usually in your code there is a component that sends requests with different parameter to external system. We expect the external system will return the same result for the same request with the same set of parameters. 
Apart from components for communications you have business components. Basically this kind components have determinate algorithm to process data. It means if it gets the same data it will produce the same result.
Third part of many applications is generate reports, formating results for consumers. Of cause there are **Integration tests** to test all components together but the big issue of this approach we rely on external system as a provider input data. When you write automatic tests you often expect that external system will return the same result for a long period of time (at least this assumption makes tests simpler). But external systems are changing. Collecting and mocking big sets data are taring and boring. Anystub will help you to freeze university.
* Document is a set of requests' parameters, response values or result's exception. Document includes information about one request.
* Stub is a collection of documents in a file. Anystub allows you to build this file automatically when you run your tests.

# Requests
Main functionality is kept in `class org.anystub.Base`. This class manages stub.
> String request(Supplier<String, E> supplier, String... keys);

This method allows you to get consistent result. When you invoke this method first times it requests external system (using supplier with `keys`) and saves the results in stub. When you invoke `request` next times it will find response using `key`s in stub and return response. Pay attention! this method provide response as `String`.

> T request(Supplier<T, E> supplier,
                                              DecoderSimple<T> decoder,
                                              EncoderSimple<T> encoder,
                                              String... keys) throws E;

If your `supplier` returns not `String` objects `request` needs to know how to convert to string and builds the objects from string. `EncoderSimple` converts object to `String`, `DecoderSimple` builds objects from `String`

> T request2(Supplier<T, E> supplier,
                                               Decoder<T> decoder,
                                               Encoder<T> encoder,
                                               String... keys) throws E;

Sometimes it's much easier to build object from several different values. `Encoder` extracts several values from object, `Decoder` builds object using several values.

# Integration
If you start reading any book about unit testing (or even TDD) you will encounter with statement you need to design your classes in certain way then you will get many benefits ... Integration tests will require from you design your components in special way. 
At this diagram is shown the trivial idea about distribute responsibilities. This is enough to have well tested project. 
![basic schema](https://drive.google.com/file/d/0B58m-kLvwBlCWEl1c1M3dUY1UVE/view)
just two notes:
* try to incorporate all functionality getting access to the data in one component (ex1. you need to get data from database: this component should convert request from domain to SQL-query and response to object, ex2. getting data from web-service: this component should convert requests from business layer to http-request);
* it's necessarily to be able to pass concrete implementation of SourceSystem to the processor.

This design of components allows your to design tests next way  
![test design](https://lh6.googleusercontent.com/xqUFs0puJ0_jdN9dzj2JFsWQ_zThM2gY8euyX2LHmOKBHDTAy9VopRc23w9pfCCew_ZuSO08_rmQKqU=w1600-h792-rw)
for test you will create extra component which reuses existed component to communicate with external system and incorporate it with stub. The goal is TestSourceSystem component is to manage requests. if the request has not been requested from real source system TestSourceSystem should request from SourceSystem otherwise to reconstruct response   from stored data. 

# Control
Response consistency is only one part for testing. 

## matching

## counting
