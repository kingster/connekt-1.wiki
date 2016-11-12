#####Register your mobile app credential on connekt

As a prerequisite to sending push notifications, connekt requires onboarding the app credentials for respective cloud messaging platform (i.e. gcm / apns / wns)


######android

	curl -X POST -H "x-api-key: connekt-api-key"  "http://host/v1/keychain/AwesomeApp/android" \
	-F appId=google-app-id -F "appKey=secret-gcm-api-key"

######ios

	curl -X POST -H "x-api-key: connekt-api-key" "http://host/v1/keychain/AwesomeApp/ios" \
	-F "password=certificate-password" -F "file=@/path/to/apns/certificate/apns_cert_awesome-app.p12"

######wns

	curl -X POST -H "x-api-key: connekt-api-key" "http://host/v1/keychain/AwesomeApp/windows" \
	-F "clientId=ms-app://my-awesome-app-wns-client-id" -F "secret=wns-secret-key"


#####Create app os stencil

An app stencil should be registered that helps transform connekt interpreted notification payload into app format payload.

	#!/bin/bash


	awesomeAppStencil='
	package com.flipkart.connekt.commons.entities.fabric;


	import com.fasterxml.jackson.databind.node.JsonNodeFactory;
	import com.fasterxml.jackson.databind.node.ObjectNode;


	public class AwesomeAppGroovy extends PNPlatformGroovyFabric{
		public String getData(String id, ObjectNode context){
			return context.toString();
		}
		public String getTopic(String id, ObjectNode context){
			return null;
		}
	}'


	strippedStencil="$(echo "$awesomeAppStencil" | tr -d '\n' | tr -d '\t')"


	stencilCreateRequest='{
	  "id": "string",
	  "engine": "GROOVY",
	  "engineFabric": "'$strippedStencil'",
	  "bucket": "GLOBAL"
	}'


	curl -X POST --header "Content-Type: application/json" --header "Accept: application/json" \
	--header "x-api-key: secret-api-key" -d "$stencilCreateRequest" "http://host/v1/stencils/"


#####Create a device registration

Register the user device’s cloud platform token in connekt.

	curl -X PUT -H "Content-Type: application/json" -H "x-api-key: secret-api-key" -d '{w
		"userId": "NA",
		"token": "APA91bHwPM1o3lb3NKQMcV949o2gsOFUEnlR3xIfVnbAEk05arrngdsOOsR33pI1KddjdBl",
		"osName": "android",
		"osVersion": "6.0",
		"appVersion": "670400",
		"brand": "motorola",
		"model": "MotoG3",
		"state": "logout"
	}' "http://host/v1/registration/push/android/awesome-app/fdb4d2071b8f53ad8f877774f0c38d07"


