# 07 — Users & JWT auth

[← Roadmap](README.md) · [Next: 08 — API keys →](08-api-keys.md)

**Goal:** people can register and log in, and every endpoint can know **who is calling**.

## Table: `users`
| Column | Type | Notes |
|---|---|---|
| id | int, PK | |
| email | varchar(320), unique | store it lowercased |
| username | varchar(50), unique | used in the public status page URL (doc 15) |
| password_hash | varchar | never the plain password |
| is_active | bool | default true |
| created_at, updated_at | timestamptz | from `TimestampMixin` |

```python
class User(TimestampMixin, Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(320), unique=True)
    password_hash: Mapped[str]
    # ... username, is_active
```

The model lives in core (`pulsecheck_core/models/user.py`), because other services read users too. The schemas, routes and security code live in the api service.

## Schemas
- `UserCreate`: email (`EmailStr`), username, password (min 8 characters)
- `UserOut`: id, email, username, created_at. It must **not** include `password_hash`.
- `TokenOut`: access_token, token_type = "bearer"

## Endpoints
| Method | Path | Auth | Notes |
|---|---|---|---|
| POST | `/api/v1/auth/register` | none | 201; 409 if the email or username is taken |
| POST | `/api/v1/auth/login` | none | OAuth2 form (fields `username` + `password`) so Swagger's **Authorize** button works. Returns `TokenOut`. |
| GET | `/api/v1/auth/me` | JWT | the current user |

The OAuth2 form field is called `username`, but you can accept the email address in it.

## Tasks
- [ ] Add dependencies: `uv add --package pulsecheck-api pyjwt "pwdlib[argon2]"`
- [ ] The `User` model in core, plus its migration
- [ ] `pulsecheck_api/security.py` with `hash_password`, `verify_password` (pwdlib's `PasswordHash.recommended()`), `create_access_token(user_id)` and `decode_token(token)`
- [ ] JWT payload: `sub` (the user id as a string) and `exp` (now + 30 minutes), signed with HS256 and `JWT_SECRET`
- [ ] A `get_current_user` dependency: read `Authorization: Bearer ...`, decode it, load the user, and return 401 if anything is wrong
- [ ] Return the same error for "unknown email" and "wrong password", so the API doesn't reveal which emails exist

## Snippet
```python
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/v1/auth/login")

async def get_current_user(
    token: Annotated[str, Depends(oauth2_scheme)],
    session: Annotated[AsyncSession, Depends(get_session)],
) -> User:
    user_id = decode_token(token)  # raises 401 on a bad or expired token
    user = await session.get(User, user_id)
    if user is None or not user.is_active:
        raise HTTPException(status_code=401)
    return user

CurrentUser = Annotated[User, Depends(get_current_user)]  # use this in routes
```

## Tests
- [ ] register → 201; the same email again → 409
- [ ] two separate tests that both register the same email both pass (proves each test's data is rolled back, doc 05)
- [ ] login with a wrong password → 401
- [ ] `/me` without a token → 401; with an expired token → 401 (use time-machine)
- [ ] `/me` with a valid token returns the right user, and the response has no `password_hash`

## Done when
- In Swagger, you can register, click **Authorize**, log in, and call `/me`

**Not in scope yet** (good stretch goals): refresh tokens, email verification, password reset.
