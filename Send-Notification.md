##### Send push notification

Trigger sending a push notification to the user device using Connekt.

	curl -X POST -H "Content-Type: application/json" -H "x-api-key: secret-api-key" -d '{
		"channel": "PN",
		"sla": "H",
		"channelData": {
			"type": "PN",
			"data": {
				"message": "Do not go gentle into that good night",
				"title": "Interstellar",
				"id": "003367e2-4c6e-483a-a86c-138b2bf669ca",
				"notificationType": "Text"
			}
		},
		"channelInfo": {
			"type": "PN",
			"ackRequired": true,
			"delayWhileIdle": af,
			"deviceIds": ["fdb4d2071b8f53ad8f877774f0c38d07"]
		false
		"meta": {}
	}' "http://host/v1/send/push/android/awesome-app"
