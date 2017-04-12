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

![basic schema](http://s3.eu-central-1.amazonaws.com/anystub/design.jpg)

this diagram means you should have a way to assign _SourceSystem_ to _Processor_ (ex. via constructor, set-method, auto-wiring and so on), and _getData_ method of _Processor_ will use _SourceSystem_ to request upstream. 

just two notes:
* try to incorporate all functionality getting access to the data in one component (ex1. you need to get data from database: this component should convert request from domain to SQL-query and response to object, ex2. getting data from web-service: this component should convert requests from business layer to http-request);
* it's necessarily to be able to pass concrete implementation of SourceSystem to the processor.

This design of components allows your to design tests next way

![test design](https://s3.eu-central-1.amazonaws.com/anystub/testdesign.jpg)

For tests you will create extra component _TestSourceSystem_ which reuses existed component _SourseSystem_ to communicate with external system and incorporate it with stub. The goal is _TestSourceSystem_ component is to manage requests this way if a request has not been requested from real source system _TestSourceSystem_ should request it from _SourceSystem_ and keep the response in stub otherwise to reconstruct response from stub. 

So requested once you've got persistent 

Testing of _SourceSystem_ is out of scope this approach. You need to consider this ideas:
* make your _SourceSystem_ components as simpler as possible. Ideally you only need to reuse well tested library like JdbcTemplate, Apache HTTP-Client and so on. 
* create unit-tests for transformations in _SourceSystem_ component. 
* during first request flow goes via _SourceSystem_. You have one-times checking this component.
* if upstream doesn't contain data yet you could create stub manually and start working without it. 
basic test might look like this:
```
Base stub = new Base();
SourceSystem upstream = new SourceSystem();
SourceSystem stubbedUpstream = new SourceSystem(){
   ClientData request(RequestParam params){
      return stub.requests(()->upstream.request(), ...);
   }
}

Processor processor = new Processor(stubbedUpstream);

ClientData result = processor.getData();

// checking result ... 

```

# Control. matching and counting

Response consistency is only one part for testing. When you write tests for your white-box system you exactly know which and how many requests should be sent to upstream. Anystub provides you methods to check behavioral of your _Processor_ component.  


