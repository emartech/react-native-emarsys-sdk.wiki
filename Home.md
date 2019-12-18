
#### Contents

- [Initialization](#initialization "Initialization")
    - [Init](#init "Init")
    - [Set Contact](#set-contact "Set Contact")
    - [Clear Contact](#clear-contact "Clear Contact")
    - [Track Custom Event](#track-custom-event "Track Custom Event")
	

- [Push](#push "Push")
    - [Set Push Token](#set-push-token "Set Push Token")
    - [Clear Push Token](#clear-push-token "Clear Push Token")
    - [Track Message Open](#track-message-open "Track Message Open")
	

- [InApp](#inapp "InApp")
    - [Pause](#pause "Pause")
    - [Resume](#resume "Resume")
    - [Set Event Handler](#set-event-handler "Set Event Handler")
	

- [Predict](#predict "Predict")
    - [Track Cart](#track-cart "Track Cart")
    - [Track Purchase](#track-purchase "Track Purchase")
    - [Track Item View](#track-item-view "Track Item View")
    - [Track Category View](#track-category-view "Track Category View")
    - [Track Search Term](#track-search-term "Track Search Term")
    - [Track Tag](#track-tag "Track Tag")
    - [Recommend Products](#recommend-products "Recommend Products")
    - [Track Recommendation Click](#track-recommendation-click "Track Recommendation Click")
	

- [DeepLink](#deeplink "DeepLink")
	- [Track Deep Link](#track-deep-link "Track Deep Link")
	

- [ApplicationCode and merchantId change](#applicationcode-and-merchantid-change "ApplicationCode and merchantId change")
	- [Change ApplicationCode](#change-applicationcode "Change ApplicationCode")
	- [Change MerchantId](#change-merchantid "Change MerchantId")
	- [Get ApplicationCode](#get-applicationcode "Get ApplicationCode")
	- [Get MerchantId](#get-merchantid "Get MerchantId")
	- [Get ContactFieldId](#get-contactfieldid "Get ContactFieldId")

	

## ApplicationCode and merchantId change	

## Initialization

### Init

	import EmarsysWrapper from "react-native-emarsys-wrapper";
	
	async init() {
		let applicationCode = "applicationCode"
		let contactFieldId = 0000
		let predictMerchantId = "predictMerchantId"

		try {
			let config = await EmarsysWrapper.init(applicationCode, contactFieldId, predictMerchantId)
		} catch (e) {
			console.log(e)
		}
	}	

### Set Contact

	import EmarsysWrapper from "react-native-emarsys-wrapper";
	
	async setContact() {
		let contactFieldValue = "user@email.com"

		try {
			let result = await EmarsysWrapper.setContact(contactFieldValue)
		} catch (e) {
			console.log(e)
		}
	}

### Clear Contact

	import EmarsysWrapper from "react-native-emarsys-wrapper";
	
	async clearContact() {
		try {
			let result = await EmarsysWrapper.clearContact()
		} catch (e) {
			console.log(e)
		}
	}

### Track Custom Event

	import EmarsysWrapper from "react-native-emarsys-wrapper";
	
	async trackCustomEvent() {

		let eventName = "testingEventName"
		let eventAttributes = {
			"customEvent-key1": "customEvent-value1",
			"customEvent-key2": "customEvent-value2",
		}

		try {
			let result = await EmarsysWrapper.trackCustomEvent(eventName, eventAttributes)
		} catch (e) {
			console.log(e)
		}
	}	

## Push

### Set Push Token

	import EmarsysWrapper from "react-native-emarsys-wrapper";

	async setPushToken() {
		let pushToken = "custom-push-token"

		try {
			let result = await EmarsysWrapper.setPushToken( pushToken )
		} catch (e) {
			console.log(e)
		}
	}

### Clear Push Token

	import EmarsysWrapper from "react-native-emarsys-wrapper";

	async clearPushToken() {
		try {
			let result = await EmarsysWrapper.clearPushToken()
		} catch (e) {
			console.log(e)
		}
	}

### Track Message Open

	import EmarsysWrapper from "react-native-emarsys-wrapper";

	async trackMessageOpen() {
		let messageId = "+43c_lODSmXqCvdOz"
	
		try {
			let result = await EmarsysWrapper.trackMessageOpen( messageId )
		} catch (e) {
			console.log(e)
		}
	}

## InApp

### Pause

	async pause() {
		try {
			let result = await EmarsysWrapper.pause()
		} catch (e) {
			console.log(e)
		}
	}



### Resume

	async resume() {
		try {
			let result = await EmarsysWrapper.resume()
		} catch (e) {
			console.log(e)
		}
	}

### Set Event Handler

	async setEventHandler() {
		try {
			let eventData = await EmarsysWrapper.setEventHandler()
		} catch (e) {
			console.log(e)
		}
	}	

## Predict

### Track Cart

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
		]
		
		try {
			let result = await EmarsysWrapper.trackCart(cartItems)
		} catch (e) {
			console.log(e)
		}
	}
	
	async trackEmptyCart() {
		let emptyCartItems = []
		
		try {
			let result = await EmarsysWrapper.trackCart(emptyCartItems)
		} catch (e) {
			console.log(e)
		}
	}
	
### Track Purchase

	async trackPurchase() {
		let orderId = "TrackPurchase-OrderID"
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
		]
		
		try {
			let result = await EmarsysWrapper.trackPurchase(orderId, cartItems)
		} catch (e) {
			console.log(e)
		}
	}

	async trackEmptyPurchase() {
		let emptyOrderId = "TrackPurchase-Empty-OrderID"
		let emptyCartItems = []
		
		try {
			let result = await EmarsysWrapper.trackPurchase(emptyOrderId, emptyCartItems)
		} catch (e) {
			console.log(e)
		}
	}

### Track Item View

	async trackItemView() {
		let itemId = "TrackItemId"
		
		try {
			let result = await EmarsysWrapper.trackItemView(itemId)
		} catch (e) {
			console.log(e)
		}
	}

### Track Category View

	async trackCategoryView() {
		let categoryPath = "Bikes > Road Bikes"

		try {
			let result = await EmarsysWrapper.trackCategoryView(categoryPath)
		} catch (e) {
			console.log(e)
		}
	}

### Track Search Term

	async trackSearchTerm() {
		let searchTerm = "searchTerm"

		try {
			let result = await EmarsysWrapper.trackSearchTerm(searchTerm)
		} catch (e) {
			console.log(e)
		}
	}

### Track Tag

	async trackTag() {
		let tagName = "tagName"

		let tagAttributes = {
			"tag-key1": "tag-value1",
			"tag-key2": "tag-value2",
		}

		try {
			let result = await EmarsysWrapper.trackTag(tagName, tagAttributes)
		} catch (e) {
			console.log(e)
		}
	}
	
### Recommend Products

	async recommendProducts() {
		let logic = "CATEGORY"

		try {
			let result = await EmarsysWrapper.recommendProducts(logic)
		} catch (e) {
			console.log("recommendProducts Fail: ", e)
		}
	}

	async recommendProductsQuery() {
		let logic = "POPULAR"
		let query = "Shoes>Pump"

		try {
			let result = await EmarsysWrapper.recommendProductsQuery(logic, query)
		} catch (e) {
			console.log("recommendProductsQuery Fail: ", e)
		}
	}

	async recommendProductsCartItems() {
		let logic = "CART"
		let cartItems = [
			{
				itemId: "103",
				price: 9.22,
				quantity: 2.4,
			},
			{
				itemId: "108",
				price: 89.99,
				quantity: 6.5,
			},
		]

		try {
			let result = await EmarsysWrapper.recommendProductsCartItems(logic, cartItems)
		} catch (e) {
			console.log(e)
		}
	}

	async recommendProductsLimit() {
		let logic = "RELATED"
		let limit = 1

		try {
			let result = await EmarsysWrapper.recommendProductsLimit(logic, limit)
		} catch (e) {
			console.log(e)
		}
	}

	async recommendProductsQueryLimit() {
		let logic = "POPULAR"
		let query = "Shoes>Pump"
		let limit = 2

		try {
			let result = await EmarsysWrapper.recommendProductsQueryLimit(logic, query, limit)
		} catch (e) {
			console.log(e)
		}
	}

	async recommendProductsCartItemsLimit() {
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
		let limit = 4

		try {
			let result = await EmarsysWrapper.recommendProductsCartItemsLimit(logic, cartItems, limit)
		} catch (e) {
			console.log(e)
		}
	}

	async recommendProductsFilters() {
		let logic = "POPULAR"
		let filters = { 
			type: "include", 
			field: "category", 
			comparison: "is", 
			expectations: "For Women",
		}

		try {
			let result = await EmarsysWrapper.recommendProductsFilters(logic, filters)
		} catch (e) {
			console.log(e)
		}
	}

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
			console.log(e)
		}
	}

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
			console.log(e)
		}
	}

    async recommendProductsLimitFilters() {
		let logic = "POPULAR"
		let limit = 5
		let filters = {}

		try {
			let result = await EmarsysWrapper.recommendProductsLimitFilters(logic, limit, filters)
		} catch (e) {
			console.log(e)
		}
    }

    async recommendProductsQueryLimitFilters() {
		let logic = "CATEGORY"
		let query = "Shoes>Pump"
		let limit = 5
		let filters = {}

		try {
			let result = await EmarsysWrapper.recommendProductsQueryLimitFilters(logic, query, limit, filters)
		} catch (e) {
			console.log(e)
		}
	}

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
			console.log(e)
		}
	}	

### Track Recommendation Click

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
			console.log(e)
		}
	}

## DeepLink

	async trackDeepLink(url) {
		if (!url) return false

		try {
			let result = await EmarsysWrapper.trackDeepLink(url)
		} catch (e) {
			console.log(e)
		}
	}


## ApplicationCode and merchantId change

### Change ApplicationCode

	async changeApplicationCode() {
		let applicationCodeChange = "applicationCode"

		try {
			let result = await EmarsysWrapper.changeApplicationCode(applicationCodeChange)
		} catch (e) {
			console.log(e)		
		}
	}

### Change MerchantId

	async changeMerchantId() {
		let predictMerchantIdChange = "merchantId"

		try {
			let result = await EmarsysWrapper.changeMerchantId(predictMerchantIdChange)
		} catch (e) {
			console.log(e)		
		}
	}

### Get ApplicationCode

	async getApplicationCode() {
		try {
			let applicationCode = await EmarsysWrapper.getApplicationCode()
		} catch (e) {
			console.log(e)		
		}
	}

### Get MerchantId

	async getMerchantId() {
		try {
			let merchantId = await EmarsysWrapper.getMerchantId()
		} catch (e) {
			console.log(e)		
		}
	}

### Get ContactFieldId

	async getContactFieldId() {
		try {
			let contactFieldId = await EmarsysWrapper.getContactFieldId()
		} catch (e) {
			console.log(e)		
		}
	}	
