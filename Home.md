# [Spike] Unit testing for Combine

## View
Testing of the view logic when written with SwiftUI harder than with UIKit. Views in SwiftUI are nested inside one another, forming a statically typed hierarchy of structs without an API to inspect the view’s content. However, there's a solution for this - [ViewInspector](https://github.com/nalexn/ViewInspector). For more reference please check [this site](https://nalexn.github.io/swiftui-unit-testing/) with a description.