# Manual - Template Based
## Overview
The first approach to expense detection in Project-K is based on handcrafted rules. We define a set of rules for Walmart store, and these rules are used to extract the expense details from the bill image. This approach is simpler than using machine learning models, but it can still be effective for simple receipts.

## Technical Details

The following modules are used primarily in the first approach:

* __OpenCV__: For image preprocessing, such as converting the image to grayscale and applying thresholding.
* __PyTesseract__: For extracting text from the preprocessed image.
* __Regular expressions__: For parsing the extracted text and identifying the expense details.

## How it Works

This approach works as follows:

* The user uploads a bill image.
* We preprocess the image and extracts the text using OpenCV and PyTesseract.
* We identify the store that issued the receipt by searching for the store's name in the extracted text. (Only made for Walmart)
* The store-specific template is used to extract the expense details from the text.
* The expense details are then parsed and returned to the user.

## Pros and Cons

### Pros:

* Simple and easy to implement.
* Can be effective for simple receipts.

### Cons:

* Not as accurate as machine learning models.
* Can be difficult to define templates for complex receipts.

## Conclusion

This approach to expense detection in Project-K is a simple and effective way to recognize expenses from bill images. It is particularly effective for simple receipts, but it can also be used for more complex receipts with some manual intervention.