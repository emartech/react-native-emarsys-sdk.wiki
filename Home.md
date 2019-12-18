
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
	- [7. Recommend Products](#7-recommend-products "Recommend Products")
	- [8. Track Recommendation Click](#8-track-recommendation-click "Track Recommendation Click")

- [DeepLink](#deeplink "DeepLink")
	- [1. Track Deep Link](#1-track-deep-link "Track Deep Link")

- [ApplicationCode and merchantId change](#1-applicationcode-and-merchantid-change "ApplicationCode and merchantId change")
	- [1. Change ApplicationCode](#2-change-applicationcode "Change ApplicationCode")
	- [2. Change MerchantId](#3-change-merchantid "Change MerchantId")
	- [3. Get ApplicationCode](#4-get-applicationcode "Get ApplicationCode")
	- [4. Get MerchantId](#5-get-merchantid "Get MerchantId")
	- [5. Get ContactFieldId](#6-get-contactfieldid "Get ContactFieldId")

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

After application setup is finished, you can use setContact method to identify the user with contactFieldValue.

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
```javascript
async trackCustomEvent() {
	let eventName = "testingEventName";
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

### Set Push Token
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

### Clear Push Token
```javascript
async clearPushToken() {
	try {
		let result = await EmarsysWrapper.clearPushToken();
	} catch (e) {
		console.log(e);
	}
}
```

### Track Message Open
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

### Pause
```javascript
async pause() {
	try {
		let result = await EmarsysWrapper.pause();
	} catch (e) {
		console.log(e);
	}
}
```

### Resume
```javascript
async resume() {
	try {
		let result = await EmarsysWrapper.resume();
	} catch (e) {
		console.log(e);
	}
}
```

### Set Event Handler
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

### Track Cart
```javascript
async trackCart() {
	let cartItems = [
		{
			itemId: "cartId-1",
			price: 1.66,
			quantity: 26.4,
		},
		{
			itemId: "cartId-2",
			price: 2.88,
			quantity: 56.5,
		},
	];
	
	try {
		let result = await EmarsysWrapper.trackCart(cartItems);
	} catch (e) {
		console.log(e);
	}
}
```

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

### Track Purchase
```javascript
async trackPurchase() {
	let orderId = "TrackPurchase-OrderID";
	let cartItems = [
		{
			itemId: "cartId-1",
			price: 2.22,
			quantity: 27.56,
		},
		{
			itemId: "cartId-2",
			price: 28.11,
			quantity: 5.6,
		},
	];
	
	try {
		let result = await EmarsysWrapper.trackPurchase(orderId, cartItems);
	} catch (e) {
		console.log(e);
	}
}
```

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

### Track Item View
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


### Track Category View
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


### Track Search Term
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


### Track Tag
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

### Recommend Products
```javascript
async recommendProducts() {
	let logic = "CATEGORY";

	try {
		let result = await EmarsysWrapper.recommendProducts(logic);
	} catch (e) {
		console.log("recommendProducts Fail: ", e)
	}
}
```

```javascript
async recommendProductsQuery() {
	let logic = "POPULAR";
	let query = "Shoes>Pump";

	try {
		let result = await EmarsysWrapper.recommendProductsQuery(logic, query);
	} catch (e) {
		console.log("recommendProductsQuery Fail: ", e)
	}
}
```

```javascript
async recommendProductsCartItems() {
	let logic = "CART";
	let cartItems = [{
		itemId: "103",
		price: 9.22,
		quantity: 2.4,
	}, {
		itemId: "108",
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
	let logic = "RELATED";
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
	let logic = "POPULAR";
	let query = "Shoes>Pump";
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
	let logic = "CATEGORY"
	let query = "Shoes>Pump"
	let filters = { 
		type: "include", 
		field: "category", 
		comparison: "IN", 
		expectations: [ "Shoes>Pump", "For Women>Shoes>Golf"],
	}

	try {
		let result = await EmarsysWrapper.recommendProductsQueryFilters(logic, query, filters)
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsCartItemsFilters() {
	let logic = "CART"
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
	]
	let filters = {}

	try {
		let result = await EmarsysWrapper.recommendProductsCartItemsFilters(logic, cartItems, filters)
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsLimitFilters() {
	let logic = "POPULAR"
	let limit = 5
	let filters = {}

	try {
		let result = await EmarsysWrapper.recommendProductsLimitFilters(logic, limit, filters)
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsQueryLimitFilters() {
	let logic = "CATEGORY"
	let query = "Shoes>Pump"
	let limit = 5
	let filters = {}

	try {
		let result = await EmarsysWrapper.recommendProductsQueryLimitFilters(logic, query, limit, filters)
	} catch (e) {
		console.log(e);
	}
}
```

```javascript
async recommendProductsCartItemsLimitFilters() {
	let logic = "CART"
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
	]
	let limit = 5
	let filters = {}

	try {
		let result = await EmarsysWrapper.recommendProductsCartItemsLimitFilters(logic, cartItems, limit, filters)
	} catch (e) {
		console.log(e);
	}
}	
```


### Track Recommendation Click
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
	}

	try {
		let result = await EmarsysWrapper.trackRecommendationClick(product)
	} catch (e) {
		console.log(e);
	}
}
```


## DeepLink
```javascript
async trackDeepLink(url) {
	if (!url) return false

	try {
		let result = await EmarsysWrapper.trackDeepLink(url)
	} catch (e) {
		console.log(e);
	}
}
```

## ApplicationCode and merchantId change

### Change ApplicationCode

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

### Change MerchantId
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

### Get ApplicationCode
```javascript
async getApplicationCode() {
	try {
		let applicationCode = await EmarsysWrapper.getApplicationCode();
	} catch (e) {
		console.log(e);
	}
}
```

### Get MerchantId
```javascript
async getMerchantId() {
	try {
		let merchantId = await EmarsysWrapper.getMerchantId();
	} catch (e) {
		console.log(e);
	}
}
```

### Get ContactFieldId
```javascript
async getContactFieldId() {
	try {
		let contactFieldId = await EmarsysWrapper.getContactFieldId();
	} catch (e) {
		console.log(e);
	}
}	
```

