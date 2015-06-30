The following is the list of errors that are reported to `onError` and `onErrorAsync` callbacks.

```Swift
imageView.moa.onError = { error, response in }
```

#### Network error

Error reported by NSURLSession like "not connected to Internet".

*error.domain*:  "NSURLErrorDomain".

*error.code*: one of the [NSURLErrorDomain error codes](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Miscellaneous/Foundation_Constants/index.html#//apple_ref/doc/constant_group/URL_Loading_System_Error_Codes).


#### Incorrect URL

*error.domain*:  "MoaHttpErrorDomain".

*error.code*: `MoaHttpErrors.InvalidUrlString`.


#### HTTP response status code is not 200

*error.domain*:  "MoaHttpImageErrorDomain".

*error.code*: `MoaHttpImageErrors.HttpStatusCodeIsNot200`.


#### Response has no Content-Type HTTP header

*error.domain*:  "MoaHttpImageErrorDomain".

*error.code*: `MoaHttpImageErrors.MissingResponseContentTypeHttpHeader `.


#### HTTP response content type is not an image

*error.domain*:  "MoaHttpImageErrorDomain".

*error.code*: `MoaHttpImageErrors.MissingResponseContentTypeHttpHeader`.


#### Failed to convert response data to UIImage

*error.domain*:  "MoaHttpImageErrorDomain".

*error.code*: `MoaHttpImageErrors.FailedToReadImageData`.