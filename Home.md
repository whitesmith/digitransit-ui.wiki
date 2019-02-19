# How to run the project

```
# Install dependencies
yarn install
# Install env-cmd
npm install -g env-cmd
```

Create an .env file with:
```
CONFIG=porto 
OTP_URL=https://mmt.portodigital.pt/otp/routers/default/ 
GEOCODING_BASE_URL=https://mmt.portodigital.pt/v1 
MAP_URL=http://{s}.basemaps.cartocdn.com/rastertiles/voyager/

REACT_APP_API_KEY=
REACT_APP_AUTH_DOMAIN=
REACT_APP_DATABASE_URL=
REACT_APP_PROJECT_ID=
REACT_APP_STORAGE_BUCKET=
REACT_APP_MESSAGING_SENDER_ID=
```

Run dev server with configs

`env-cmd .env yarn dev`

# Deploy

```
bundle install
cap production deploy
```
