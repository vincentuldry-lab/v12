# ShibaBox V18.1 Twitch Setup Helper

Cette version ne peut pas créer tes clés Twitch automatiquement, mais elle corrige l'erreur moche et ajoute une page d'aide claire.

## À faire dans Railway → Variables

TWITCH_CLIENT_ID=ton_client_id
TWITCH_CLIENT_SECRET=ton_client_secret
PUBLIC_BASE_URL=https://ton-site.up.railway.app
SESSION_SECRET=une_phrase_super_longue
BROADCASTER_LOGIN=kazaelia

## À faire dans Twitch Developer Console

Créer une application Twitch, puis mettre comme OAuth Redirect URL :

https://ton-site.up.railway.app/auth/twitch/callback
