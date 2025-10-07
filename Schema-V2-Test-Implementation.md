```python
import falcon.asgi
import uvicorn
import pydantic
import marshmallow
import marshmallow_dataclass
from falcon_utils.v2.schema.asgi import map_data, map_query


class UserQuerySchema(pydantic.BaseModel):
    page: int
    page_size: int | None = pydantic.Field(default=None)


class UserRequestSchema(pydantic.BaseModel):
    first_name: str
    middle_name: str
    last_name: str


class AddressRequestSchema(marshmallow.Schema):
    address_line_1 = marshmallow.fields.Str(required=True)
    address_line_2 = marshmallow.fields.Str(required=False)


@marshmallow_dataclass.dataclass
class EmailRequestSchema:
    email: str


class UserRoute:
    @falcon.before(map_query, schema=UserQuerySchema)
    async def on_get(self, req: falcon.asgi.Request, resp: falcon.asgi.Response):
        resp.media = req.context.query.model_dump()

    @falcon.before(map_data, schema=UserRequestSchema)
    async def on_post(self, req: falcon.asgi.Request, resp: falcon.asgi.Response):
        resp.media = req.context.data.model_dump()


class AddressRoute:
    @falcon.before(map_data, schema=AddressRequestSchema)
    async def on_post(self, req: falcon.asgi.Request, resp: falcon.asgi.Response):
        resp.media = req.context.data


class EmailRoute:
    @falcon.before(map_data, schema=EmailRequestSchema)
    async def on_post(self, req: falcon.asgi.Request, resp: falcon.asgi.Response):
        resp.media = EmailRequestSchema.Schema().dump(req.context.data)


async def error_handler(req, resp, exception, *args, **kwargs):
    print(exception, args, kwargs)


app = falcon.asgi.App()

app.add_route("/user", UserRoute())
app.add_route("/email", EmailRoute())
app.add_route("/address", AddressRoute(), compile=True)

app.add_error_handler(Exception, error_handler)

if __name__ == "__main__":
    uvicorn.run(app)
```