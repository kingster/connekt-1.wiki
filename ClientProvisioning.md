#####Create a push notification sender privilege group for your app

    curl -X POST --header "Content-Type: application/json" --header "Accept: application/json" \
    --header "x-api-key: secret-api-key" -d "SEND_AWESOME-APP, REGISTRATION_READ_AWESOME-APP" \
    "http://host/v1/client/grant/GROUP/awesome-app-sender"

#####Create your client and add to the sender group created above

    curl -X POST --header "Content-Type: application/json" --header "Accept: application/json" \
    --header "x-api-key: secret-api-key" -d "{
      \"userId\": \"pusher\",
      \"groups\": \"awesome-app-sender\",
      \"contact\": \"contact@pusher.com\"
    }" "http://host/v1/client/create"

#####Configure your client sla in Connekt

    curl -X PUT --header "Content-Type: application/json" --header "Accept: application/json" \
    --header "x-api-key: secret-api-key" -d "{
      \"channel\": \"push\",
      \"maxRate\": 50000,
      \"platforms\": \"ANDROID,IOS\"
    }" "http://host/v1/client/create/pusher/configuration"

