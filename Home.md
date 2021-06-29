# [Spike] Unit testing for Combine

## View
Testing of the view logic when written with SwiftUI is harder than with UIKit. Views in SwiftUI are nested inside one another, forming a statically typed hierarchy of structs without an API to inspect the view’s content. However, there's a solution for this - [ViewInspector](https://github.com/nalexn/ViewInspector). For more reference please check [this site](https://nalexn.github.io/swiftui-unit-testing/) with a description of this library.

## ViewModel
No change here - we should still use protocols for e.g. API client to be able to exchange object with a mocked one.

## Synchronous tests with Combine
While working on this spike, one of the requirements was to make sure that we will be still using synchronous tests. In our previous app we were using a wrapper for `DispatchQueue`, so we could change it to a mocked one in tests. With Combine situation is similar. Apple has released a new `Scheduler` protocol. This allows us to specify how and when the code will be executed.

As an example please check [HomeViewModel](https://github.com/Piotr-Sekara-Intent/CombineSpike/blob/main/CombineSpike/Modules/Home/HomeViewModel.swift) and its tests in [HomeViewModelSpecs](https://github.com/Piotr-Sekara-Intent/CombineSpike/blob/main/CombineSpikeTests/Specs/Modules/Home/HomeViewModelSpecs.swift).

## Mocking URLSession to make synchronous API client tests
This might sound like a bad workaround, however, there was no other way. When using Combine we need to use also [`URLSession.dataTaskPublisher(for:)`](https://developer.apple.com/documentation/foundation/urlsession/3329708-datataskpublisher) to produce a publisher for our request. What's bad here is that we're not able to override this function and also this function produces a result with some delay even when we try to mock API call's by using [URLProtocol](https://developer.apple.com/documentation/foundation/urlprotocol).

The only way that I have found was to add a `URLSessionProtocol` protocol and implement in both `URLSession` and `MockURLSession` a function `data(with:)` which was used in `APIClient`. We could also create a new class that will inherit from `URLSession` and implement this function, but in this case, IMHO it's the same as we will use just an extension.

I'm not super happy with this solution, but AFAIK there's no other way to make synchronous tests with `URLSession` when using Combine.

As an example please check [DefaultAPIClient](https://github.com/Piotr-Sekara-Intent/CombineSpike/blob/main/CombineSpike/API/DefaultAPIClient.swift) and its tests in [DefaultAPIClientSpecs](https://github.com/Piotr-Sekara-Intent/CombineSpike/blob/main/CombineSpikeTests/Specs/API/DefaultAPIClientSpecs.swift).
