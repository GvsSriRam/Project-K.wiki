# Generic - Gemini Pro Integration

## Overview

This approach to expense detection in Project-K uses the Gemini Pro Vision model from Google Cloud Platform. This model is a powerful machine learning model that can recognize expenses from any generic bill, regardless of the store.

## Technical Details

The following technical stack is used in the second approach:

* Google Cloud Platform - Vertex AI: For accessing the Gemini Pro Vision model.

## How it Works

This approach works as follows:

* The user uploads a bill image to Project-K.
* We send the image to the Gemini Pro Vision model for analysis.
* The model returns a JSON response that contains the expense details.
* We parse the JSON response and returns the expense details to the user.

## Pros and Cons

### Pros:

* Works for any generic bill, regardless of the store.
* Accurate and reliable.

### Cons:

* Requires a paid subscription to Google Cloud Platform.

## Conclusion

The second approach to expense detection in Project-K is a powerful and accurate way to recognize expenses from any generic bill. It is particularly useful for receipts from stores that are not supported by the first approach.