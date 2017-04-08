# Intro:
1. Real system, external system, upstream. In the application it reflects as a component in your application that communicates with external system to obtain data. Usually in your code there is a component that sends requests with different parameter to external system. We expect the external system will return the same result for the same request with the same set of parameters. 
Apart from components for communications you have business components. Basically this kind components have determinate algorithm to process data. It means if it gets the same data it will produce the same result.
Third part of many applications is generate reports, formating results for consumers. Of cause there are **Integration tests** to test all components together but the big issue of this approach we rely on external system as a provider input data. When you write automatic tests you often expect that external system will return the same result for a long period of time (at least this assumption makes tests simpler). But external systems are changing. Collecting and mocking big sets data are taring and boring. Anystub will help you to freeze university.
1. Document is a set of requests' parameters, response values or result's exception. Document includes information about one request.
1. Stub is a collection of documents in a file. Anystub allows you to build this file automatically when you run your tests.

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



# Control
Response consistency is only one part for testing. 

## matching

## counting
