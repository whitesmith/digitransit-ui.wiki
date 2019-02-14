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
MAP_URL=http://tile.stamen.com/toner-lite/
```

Run dev server with configs

`env-cmd .env yarn dev`

# Deploy

```
bundle install
cap production deploy
```
