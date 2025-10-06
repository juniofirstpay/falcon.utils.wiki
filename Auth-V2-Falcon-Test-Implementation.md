```python
import falcon.asgi
import uvicorn
from falcon_utils.auth_v2 import Authentication, JWTAuthenticator, UserAPIProto
import json
import base64
import jwt

from datetime import datetime, timedelta, UTC

from cryptography.hazmat.primitives.asymmetric.rsa import generate_private_key


private_key = generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

jwt_public_key = json.dumps(
    [
        {
            "kty": "RSA",
            "kid": "my-mid-id",
            "use": "sig",
            "alg": "RS256",
            "n": base64.b64encode(
                public_key.public_numbers().n.to_bytes(256, "big")
            ).decode(),
            "e": base64.b64encode(
                public_key.public_numbers().e.to_bytes(4, "big")
            ).decode(),
        }
    ]
)


auth = Authentication(user_cls=UserAPIProto)
auth.add_authenticator(
    "jwt",
    JWTAuthenticator(
        "x-jwt",
        {
            "verify_signature": True,
            "require": ["iat", "exp", "sub", "aud"],
            "verify_aud": False,
            "verify_iss": False,
            "verify_exp": True,
            "verify_iat": True,
            "verify_nbf": True,
            "strict_aud": False,
        },
        {"str": jwt_public_key},
    ),
)


class JWTRoute:
    async def on_post(self, req: falcon.asgi.Request, resp: falcon.asgi.Response):
        try:
            data = await req.media
            iat = datetime.now(UTC)
            exp = iat + timedelta(seconds=300)
            aud = "core,programs"
            iss = "junio"
            sub = data["sub"]

            resp.media = jwt.encode(
                {
                    "iat": iat,
                    "exp": exp,
                    "sub": sub,
                    "iss": iss,
                    "aud": aud,
                    "kid": "my-mid-id",
                },
                key=private_key,
                algorithm="RS256",
                headers={"alg": "RS256", "typ": "JWT"},
            )
        except Exception as e:
            print(e)
            raise e


class OpenRoute:
    async def on_get(self, req: falcon.asgi.Request, resp: falcon.asgi.Response):
        resp.media = "open"


class ClosedRoute:
    @falcon.before(auth.authenticate(allowed_auth_schemes=["jwt"]), is_async=True)
    async def on_get(self, req: falcon.asgi.Request, resp: falcon.asgi.Response):
        resp.media = "closed"


app = falcon.asgi.App()

app.add_route("/jwt", JWTRoute())
app.add_route("/open", OpenRoute())
app.add_route("/closed", ClosedRoute())

if __name__ == "__main__":
    uvicorn.run(app)

```