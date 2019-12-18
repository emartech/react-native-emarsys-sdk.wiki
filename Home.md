
#### Contents

- [Usage](#usage "Usage")
- [Initialization](#initialization "Initialization")
	- [1. Init](#1-init "Init")
	- [2. Set Contact](#2-set-contact "Set Contact")
	- [3. Clear Contact](#3-clear-contact "Clear Contact")
	- [4. Track Custom Event](#4-track-custom-event "Track Custom Event")

- [Push](#push "Push")
	- [1. Set Push Token](#1-set-push-token "Set Push Token")
	- [2. Clear Push Token](#2-clear-push-token "Clear Push Token")
	- [3. Track Message Open](#3-track-message-open "Track Message Open")

- [InApp](#inapp "InApp")
	- [1. Pause](#1-pause "Pause")
	- [2. Resume](#2-resume "Resume")
	- [3. Set Event Handler](#3-set-event-handler "Set Event Handler")

- [Predict](#predict "Predict")
	- [1. Track Cart](#1-track-cart "Track Cart")
	- [2. Track Purchase](#2-track-purchase "Track Purchase")
	- [3. Track Item View](#3-track-item-view "Track Item View")
	- [4. Track Category View](#4-track-category-view "Track Category View")
	- [5. Track Search Term](#5-track-search-term "Track Search Term")
	- [6. Track Tag](#6-track-tag "Track Tag")
	- [7. Recommended Products](#7-recommend-products "Recommended Products")
		- [7.1. Recommendation Logic](#71-recommendation-logic "Recommendation Logic")
		- [7.2. Recommendation Query](#72-recommendation-query "Recommendation Query")
		- [7.3. Recommendation Limit](#73-recommendation-limit "Recommendation Limit")
		- [7.4. Recommendation Filters](#74-recommendation-filters "Recommendation Filters")
	- [8. Track Recommendation Click](#8-track-recommendation-click "Track Recommendation Click")

- [DeepLink](#deeplink "DeepLink")
	- [1. Track Deep Link](#1-track-deep-link "Track Deep Link")

- [ApplicationCode and merchantId change](#applicationcode-and-merchantid-change "ApplicationCode and merchantId change")
	- [1. Change ApplicationCode](#1-change-applicationcode "Change ApplicationCode")
	- [2. Change MerchantId](#2-change-merchantid "Change MerchantId")
	- [3. Get ApplicationCode](#3-get-applicationcode "Get ApplicationCode")
	- [4. Get MerchantId](#4-get-merchantid "Get MerchantId")
	- [5. Get ContactFieldId](#5-get-contactfieldid "Get ContactFieldId")

## Usage
```javascript
import EmarsysWrapper from "react-native-emarsys-wrapper";
```


## Initialization

### 1. Init

To configure the SDK, the following has to be done before using.

> `Note`
>
> applicationCode: is needed if you want to use Mobile Engage features
>
> predictMerchantId: is needed if you want to use Predict features

```javascript
async init() {
	let applicationCode = "applicationCode";
	let contactFieldId = 123;
	let predictMerchantId = "predictMerchantId";
	try {
		let config = await EmarsysWrapper.init(applicationCode, contactFieldId, predictMerchantId);
	} catch (e) {
		console.log(e);
	}
}
```

### 2. Set Contact

After application setup is finished, you can use setContact method to identify the user with a contactFieldValue. Without setContact all events will be tracked as anonymous usage. 

```javascript
async setContact() {
	let contactFieldValue = "user@email.com";
	try {
		let result = await EmarsysWrapper.setContact(contactFieldValue);
	} catch (e) {
		console.log(e);
	}
}
```

### 3. Clear Contact

When the user signs out, we should use the clearContact method. The method is going to automatically log in an anonymous user instead of the one leaving.

> `Note`
>
> No need to call clearContact every time, even if the user isn't logged in. Just make sure it is called when the user logs out of the application.

```javascript
async clearContact() {
	try {
		let result = await EmarsysWrapper.clearContact();
	} catch (e) {
		console.log(e);
	}
}
```

### 4. Track Custom Event

If you want to track custom events, the trackCustomEvent method should be used, where the eventName parameter is required, but the eventAttributes are optional.

```javascript
async trackCustomEvent() {
	let eventName = "customEventName";
	let eventAttributes = {
		"customEvent-key1": "customEvent-value1",
		"customEvent-key2": "customEvent-value2",
	}
	try {
		let result = await EmarsysWrapper.trackCustomEvent(eventName, eventAttributes);
	} catch (e) {
		console.log(e);
	}
}
```


## Push

### 1. Set Push Token

The Emarsys SDK automatically handles setPushToken for the device and it is recommended to leave this to the SDK. However if you have your custom implementation of MessagingService, please use the setPushToken() method, to set the pushToken.

```javascript
async setPushToken() {
	let pushToken = "custom-push-token";
	try {
		let result = await EmarsysWrapper.setPushToken( pushToken );
	} catch (e) {
		console.log(e);
	}
}
```

### 2. Clear Push Token

If you want to remove pushToken for the Contact, please use clearPushToken() method.

```javascript
async clearPushToken() {
	try {
		let result = await EmarsysWrapper.clearPushToken();
	} catch (e) {
		console.log(e);
	}
}
```

### 3. Track Message Open

The Emarsys SDK automatically handles whether the push messages have been opened, however, if you want to track it manually the trackMessageOpen method should be used, where the messageId parameter is required.

```javascript
async trackMessageOpen() {
	let messageId = "push-message-ID";

	try {
		let result = await EmarsysWrapper.trackMessageOpen( messageId );
	} catch (e) {
		console.log(e);
	}
}
```


## InApp

### 1. Pause

When a critical activity starts and should not be interrupted by InApp, use pause to pause InApp messages.

```javascript
async pause() {
	try {
		let result = await EmarsysWrapper.pause();
	} catch (e) {
		console.log(e);
	}
}
```

### 2. Resume

In order to show inApp messages after being paused, use the resume method.

```javascript
async resume() {
	try {
		let result = await EmarsysWrapper.resume();
	} catch (e) {
		console.log(e);
	}
}
```

### 3. Set Event Handler

In order to react to an event, triggered from the InApp message, you can register for it using the setEventHandler method.

```javascript
async setEventHandler() {
	try {
		let eventData = await EmarsysWrapper.setEventHandler();
	} catch (e) {
		console.log(e);
	}
}
```


## Predict

We won't go into the details to introduce how Predict works, and what its capabilities are, rather we aim to explain the mapping between the Predict commands and our interface. Please visit Predict's [documentation](https://dev.emarsys.com/v2/web-extend-command-reference/web-extend-availabilityzone) for more information.

### 1. Initialization

To use the Predict functionality you have to setup your merchantId during the initialization of the SDK. In order to track Predict events, you can use the methods available on our Predict interface.

### 2. Track Cart

When you want to track the cart items in the basket, you can call the trackCart method with a list of CartItems. CartItem is an interface that can be used in your application for your own CartItems and then simply use the same items with the SDK.

```javascript
async trackCart() {
	let cartItems = [{
		itemId: "cartId-1", 
		price: 1.66, 
		quantity: 26.4, 
	}, {
		itemId: "cartId-2", 
		price: 2.88, 
		quantity: 56.5, 
	}];

	try {
		let result = await EmarsysWrapper.trackCart(cartItems);
	} catch (e) {
		console.log(e);
	}
}
```

When you want to track empty basket.

```javascript
async trackEmptyCart() {
	let emptyCartItems = [];

	try {
		let result = await EmarsysWrapper.trackCart(emptyCartItems)
	} catch (e) {
		console.log(e);
	}
}
```

### 3. Track Purchase

To report a purchase event, you should call trackPurchase with the items purchased and with an orderId.

```javascript
async trackPurchase() {
	let orderId = "TrackPurchase-OrderID";
	let cartItems = [{
		itemId: "cartId-1",
		price: 2.22,
		quantity: 27.56,
	}, {
		itemId: "cartId-2",
		price: 28.11,
		quantity: 5.6,
	}];

	try {
		let result = await EmarsysWrapper.trackPurchase(orderId, cartItems);
	} catch (e) {
		console.log(e);
	}
}
```

To report a purchase event with empty basket.

```javascript
async trackEmptyPurchase() {
	let emptyOrderId = "TrackPurchase-Empty-OrderID";
	let emptyCartItems = [];

	try {
		let result = await EmarsysWrapper.trackPurchase(emptyOrderId, emptyCartItems);
	} catch (e) {
		console.log(e);
	}
}
```

### 4. Track Item View

If an item was viewed, use the trackItemView method with an itemId as required parameter.

```javascript
	async trackItemView() {
		let itemId = "TrackItemId";

		try {
			let result = await EmarsysWrapper.trackItemView(itemId);
		} catch (e) {
			console.log(e);
		}
	}
```

### 5. Track Category View

When the user navigates between the categories, you should call trackCategoryView in every navigation. Be aware to send categoryPath in the required format. Please visit Predict's documentation for more information.

```javascript
async trackCategoryView() {
	let categoryPath = "Bikes > Road Bikes";

	try {
		let result = await EmarsysWrapper.trackCategoryView(categoryPath);
	} catch (e) {
		console.log(e);
	}
}
```

### 6. Track Search Term

To report search terms entered by the contact, use trackSearchTerm method.

```javascript
async trackSearchTerm() {
	let searchTerm = "searchTerm";

	try {
		let result = await EmarsysWrapper.trackSearchTerm(searchTerm);
	} catch (e) {
		console.log(e);
	}
}
```

### 7. Track Tag

To track custom tags, use the trackTag method, where, the eventName parameter is required, but the tagAttributes is optional.

```javascript
async trackTag() {
	let tagName = "tagName";
	let tagAttributes = {
		"tag-key1": "tag-value1",
		"tag-key2": "tag-value2",
	}

	try {
		let result = await EmarsysWrapper.trackTag(tagName, tagAttributes);
	} catch (e) {
		console.log(e);
	}
}
```

### 8. Recommend Products

With the Emarsys SDK you can ask for product recommendations based on different recommendation logics.

> `Note`
>
> For more information of the recommender logics, please visit [the official documentation].(https://help.emarsys.com/hc/en-us/articles/115004662189-Web-Recommender-logics "The Official Documentation")

The currently supported logics are:
- SEARCH - based on searchTerm
- CART - based on cartItems
- RELATED - based on itemViewId
- CATEGORY - based on categoryPath
- ALSO_BOUGHT - based on itemViewId
- POPULAR - based on categoryPath
- PERSONAL - based on current browsing and activity
- HOME - based on most recent browsing behaviour

query - Query string extends recommended logics.
limit - You can limit the number of recommended products received by defining a limit. This is an optional parameter, by default its value is 5.

	  * @param required array cartItems - Array of cartItems, can be empty.
	  * 	@param itemId - cartItem ID.
	  *		@param price - cartItem price.
	  * 	@param quantity - cartItem quantity.
	  * 
	  * 	Empty cart:
	  * 	let cartItems = []

	  * @param required object filters - You can filter product recommendations with the SDK by building RecommendationFilters. , please visit [https://dev.emarsys.com/v2/web-extend-command-reference/web-extend-exclude the official documentation].(https://help.emarsys.com/hc/en-us/articles/115004662189-Web-Recommender-logics "The Official Documentation")
	  * 	@param required string type - There are two types of filters: exclude or include.
	  * 	@param required string field - String extends Type of recommended logics.
	  * 	@param required string comparison - In every case there are four types of comparators you can use to compare your chosen field to expectations:
	  * 		is - checking if the field is matching the value
	  * 		in - any of the values has a match with the field
	  * 		has - One of the field values is equal to expectation value (applicable only to fields containing multiple values)
	  * 		overlaps - One or more of the field values are found in expectation values (applicable only to fields containing multiple values)	  
	  * 	@param required string/array expectations - String/Array of strings extends Comparison of recommended logics.


```javascript
async recommendProducts() {
	let logic = "CATEGORY";

	try {
		let result = await EmarsysWrapper.recommendProducts(logic);
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsQuery() {
	let logic = "POPULAR"; /*<string>*/
	let query = "Shoes>Pump"; /*<string>*/

	try {
		let result = await EmarsysWrapper.recommendProductsQuery(logic, query);
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsCartItems() {
	let logic = "CART"; /*<string>*/
	let cartItems = [{
		itemId: "103", /*<string>*/
		price: 9.22,
		quantity: 2.4,
	}, {
		itemId: "108", /*<string>*/
		price: 89.99,
		quantity: 6.5,
	}];

	try {
		let result = await EmarsysWrapper.recommendProductsCartItems(logic, cartItems);
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsLimit() {
	let logic = "RELATED"; /*<string>*/
	let limit = 1;

	try {
		let result = await EmarsysWrapper.recommendProductsLimit(logic, limit);
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsQueryLimit() {
	let logic = "POPULAR"; /*<string>*/
	let query = "Shoes>Pump"; /*<string>*/
	let limit = 2;

	try {
		let result = await EmarsysWrapper.recommendProductsQueryLimit(logic, query, limit);
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsCartItemsLimit() {
	let logic = "CART";
	let cartItems = [{
		itemId: "103",
		price: 299,
		quantity: 26.4,
	}, {
		itemId: "108",
		price: 289.99,
		quantity: 56.5,
	}];
	let limit = 4;

	try {
		let result = await EmarsysWrapper.recommendProductsCartItemsLimit(logic, cartItems, limit);
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsFilters() {
	let logic = "POPULAR";
	let filters = {
		type: "include",
		field: "category",
		comparison: "is",
		expectations: "For Women",
	};

	try {
		let result = await EmarsysWrapper.recommendProductsFilters(logic, filters);
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsQueryFilters() {
	let logic = "CATEGORY";
	let query = "Shoes>Pump";
	let filters = {
		type: "include",
		field: "category",
		comparison: "IN",
		expectations: [ "Shoes>Pump", "For Women>Shoes>Golf"],
	};

	try {
		let result = await EmarsysWrapper.recommendProductsQueryFilters(logic, query, filters);
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsCartItemsFilters() {
	let logic = "CART";
	let cartItems = [{
		itemId: "103",
		price: 299,
		quantity: 26.4,
	}, {
		itemId: "108",
		price: 289.99,
		quantity: 56.5,
	}];
	let filters = {};

	try {
		let result = await EmarsysWrapper.recommendProductsCartItemsFilters(logic, cartItems, filters);
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsLimitFilters() {
	let logic = "POPULAR";
	let limit = 5;
	let filters = {};

	try {
		let result = await EmarsysWrapper.recommendProductsLimitFilters(logic, limit, filters);
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsQueryLimitFilters() {
	let logic = "CATEGORY";
	let query = "Shoes>Pump";
	let limit = 5;
	let filters = {};

	try {
		let result = await EmarsysWrapper.recommendProductsQueryLimitFilters(logic, query, limit, filters);
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsCartItemsLimitFilters() {
	let logic = "CART";
	let cartItems = [
		{
			itemId: "103",
			price: 299,
			quantity: 26.4,
		},
		{
			itemId: "108",
			price: 289.99,
			quantity: 56.5,
		},
	];
	let limit = 5;
	let filters = {};

	try {
		let result = await EmarsysWrapper.recommendProductsCartItemsLimitFilters(logic, cartItems, limit, filters);
	} catch (e) {
		console.log(e);
	}
}
```

### 9. Track Recommendation Click
```javascript
async trackRecommendationClick() {
	let product = {
		productId: "productId", //String
		title: "title", //String
		linkUrl: "http://linkUrl.com/test", //URL
		feature: "feature", //String
		cohort: "awesome", //String
		imageUrl: "http://productURL.com/imageUrl", //URL
		zoomImageUrl: "http://productURL.com/zoomImageUrl", //URL
		categoryPath: "productCategoryPath", //String
		productDescription: "productDescription", //String
		album: "productAlbum", //String
		actor: "productActor", //String
		artist: "productArtist", //String
		author: "productAuthor", //String
		brand: "productBrand", //String
		customFields: {
			productTestKey1: "productTestValue1", //<String, String>
			productTestKey2: "productTestValue2", //<String, String>
			productTestKey3: "productTestValue3", //<String, String>
		},
		available: true, //Boolean
		price: 45.67, //Float
		msrp: 2.45, //Float
		year: 2019, //Integer
	};

	try {
		let result = await EmarsysWrapper.trackRecommendationClick(product);
	} catch (e) {
		console.log(e);
	}
}
```


## DeepLink

### 1. Track Deep Link
```javascript
async trackDeepLink(url) {
	if (!url) return false;

	try {
		let result = await EmarsysWrapper.trackDeepLink(url);
	} catch (e) {
		console.log(e);
	}
}
```


## ApplicationCode and merchantId change

### 1. Change ApplicationCode

Emarsys SDK now provides a solution for applicationCode and merchantId change in a convenient way, without restarting the SDK.

```javascript
async changeApplicationCode() {
	let applicationCodeChange = "applicationCode";

	try {
		let result = await EmarsysWrapper.changeApplicationCode(applicationCodeChange);
	} catch (e) {
		console.log(e);
	}
}
```

### 2. Change MerchantId
```javascript
async changeMerchantId() {
	let predictMerchantIdChange = "merchantId";

	try {
		let result = await EmarsysWrapper.changeMerchantId(predictMerchantIdChange);
	} catch (e) {
		console.log(e);
	}
}
```

### 3. Get ApplicationCode
```javascript
async getApplicationCode() {
	try {
		let applicationCode = await EmarsysWrapper.getApplicationCode();
	} catch (e) {
		console.log(e);
	}
}
```

### 4. Get MerchantId
```javascript
async getMerchantId() {
	try {
		let merchantId = await EmarsysWrapper.getMerchantId();
	} catch (e) {
		console.log(e);
	}
}
```

### 5. Get ContactFieldId
```javascript
async getContactFieldId() {
	try {
		let contactFieldId = await EmarsysWrapper.getContactFieldId();
	} catch (e) {
		console.log(e);
	}
}
```

