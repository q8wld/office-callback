# office-callback

The return page for Prime Office sign-ins (https://office.primestores.co/oauth/callback).
Some services (Meta) refuse a return address on the local machine, so they come back here,
and this page hands the browser straight to the office brain at http://127.0.0.1:8787/oauth/callback
with the same query. It stores and sends nothing anywhere else. The one-time code is useless
without the PKCE secret that only the brain holds.
