# chipitin-oauth

Página de regreso del inicio de sesión de las conexiones (MCP) de Chipitín.
Toma la IP de la red de casa que viene al final de `state` y reenvía el código a `http://<IP>/oauth/vuelta`.
No guarda nada. El código no sirve sin el secreto PKCE, que nunca sale de la placa.
