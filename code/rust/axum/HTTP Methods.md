How they handle the 10 common methods:

|Method|`axum` Support|`reqwest` Support|
|---|---|---|
|**`GET`**|Built-in macro/routing (`routing::get`)|Dedicated `.get()` helper function|
|**`POST`**|Built-in macro/routing (`routing::post`)|Dedicated `.post()` helper function|
|**`PUT`**|Built-in macro/routing (`routing::put`)|Manual builder (`Method::PUT`)|
|**`DELETE`**|Built-in macro/routing (`routing::delete`)|Manual builder (`Method::DELETE`)|
|**`PATCH`**|Built-in macro/routing (`routing::patch`)|Manual builder (`Method::PATCH`)|
|**`HEAD`**|Built-in routing (`routing::head`)|Manual builder (`Method::HEAD`)|
|**`OPTIONS`**|Built-in routing (`routing::options`)|Manual builder (`Method::OPTIONS`)|
|**`TRACE`**|Built-in routing (`routing::trace`)|Manual builder (`Method::TRACE`)|
|**`CONNECT`**|Built-in routing (`routing::connect`)|Manual builder (`Method::CONNECT`)|
|**`QUERY`**|**Built-in routing (`routing::query`)**|**Manual builder (`Method::QUERY`)**|
LjrLyFMpY1gcZx4w