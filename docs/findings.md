# API Findings — Restful-Booker

> **Author:** Aniruddha Yadav
> **Date:** 10 December 2026
> **API:** https://restful-booker.herokuapp.com
> **Runner:** Newman 6.2.3, one iteration, no CSV data
> **Result:** 33 requests, 136 assertions, 0 failures

This file records what I saw on 10 December 2026. The numbers in the Newman section come from `npm run test:report`. The last section is a separate set of single requests I sent the same day, outside the collection. I am not repeating an older write-up.

I also read the published apidoc data at `https://restful-booker.herokuapp.com/apidoc/api_data.js` so I could tell a documented example apart from something the file never mentions.

---

## Newman run

| Item | Observed |
|------|----------|
| Command | `npm run test:report` |
| Iterations | 1 |
| Requests | 33 |
| Assertions | 136, all passed |
| Duration | 887 ms |
| Response time | average 7 ms, minimum 5 ms, maximum 50 ms |
| Data received | 22.83 kB |
| Booking created and deleted | `796` (Wilburn Hilpert) |

`GET /ping` was the slowest call, at 50 ms. Every other request in the log was between 5 ms and 9 ms. The collection asserts `pm.response.responseTime < 3000` on every request. That budget held, with a wide margin, on this run. I did not see a slow first call beyond that 50 ms ping.

The auth script saves the token and logs only that it was saved. The HTML report omits `Cookie` and `Authorization` headers and hides the body of the successful auth response, so the report does not contain the token.

---

## 1. Behaviour that matches the apidoc examples

**Ping returns 201.** `GET /ping` returned **201 Created**, body `Created`, `Content-Type: text/plain; charset=utf-8`. The apidoc example for Ping is `HTTP/1.1 201 Created`, with the text "Default HTTP 201 response". The field group in that file is labeled "Success 200", and the example is 201. The wire response matched the example.

**Create, read, update, and partial update return 200 with the booking.** `POST /booking` for the happy path returned **200** and:

```json
{"bookingid":796,"booking":{"firstname":"Wilburn","lastname":"Hilpert","totalprice":150,"depositpaid":true,"bookingdates":{"checkin":"2025-01-15","checkout":"2025-01-20"},"additionalneeds":"Breakfast"}}
```

`GET /booking/796` with `Accept: application/json` returned **200** and the same booking without the `bookingid` wrapper. `totalprice` was 150 and `depositpaid` was true. The JSON schema assertions passed.

`PUT /booking/796` with the cookie token returned **200** and `firstname` `UpdatedFirst`, `lastname` `UpdatedLast`, `totalprice` 250, `depositpaid` false. `PATCH /booking/796` then returned **200** with `firstname` `PatchedFirst`, `totalprice` 99, and `lastname` still `UpdatedLast`. `PUT` with `Authorization: Basic` for `admin:password123` returned **200** and `firstname` `BasicAuthFirst`.

**Delete returns 201.** `DELETE /booking/796` with the cookie token returned **201 Created**, body `Created`, `Content-Type: text/plain; charset=utf-8`. The apidoc example for DeleteBooking is `HTTP/1.1 201 Created`, again under a field group labeled "Success 200", with the text "Default HTTP 201 response". The following `GET /booking/796` with `Accept: application/json` returned **404 Not Found**, body `Not Found`.

**Cookie and Basic auth are the documented credentials.** The apidoc lists `Cookie: token=<token>` and `Authorization: Basic ...` on update and delete. Both succeeded on booking 796, as above.

**Filtered list.** `GET /booking?firstname=Wilburn&lastname=Hilpert` returned **200** and `[{"bookingid":796}]`.

**Price 0 is stored.** `POST /booking` with `totalprice` 0 and `additionalneeds` `""` returned **200**. The body had `bookingid` 797 and `totalprice` 0. The suite does not delete this booking; I deleted 797 after the run.

---

## 2. Status codes that are unusual, and what the apidoc says

| # | Call | What I got | What the apidoc file says |
|---|------|------------|---------------------------|
| B-001 | `POST /auth` with a wrong password, an empty object, a missing username, a missing password, or username `not-a-user` | **200** and exactly `{"reason":"Bad credentials"}`. No `token` field. The password was not in the body. | CreateToken's only example is **200** with a `token`. The file has no error example and no "Bad credentials" text. |
| B-002 | `DELETE /booking/796` with a valid cookie | **201**, body `Created` | The example is `HTTP/1.1 201 Created`. A typical delete would use 204. This API's example is 201, and that is what I received. |
| B-003 | `GET /ping` | **201**, body `Created` | The example is `HTTP/1.1 201 Created`. Same body text as a successful delete. |
| B-004 | `GET /booking/796` with `Accept: text/plain` | **418 I'm a teapot**, body `I'm a Teapot`, `Content-Type: text/plain; charset=utf-8` | GetBooking says `Accept` may be `application/json` or `application/xml`. The file does not mention 418. |
| B-005 | `GET /booking` with `Accept: application/xml` | **200**, body is a JSON array of `{bookingid}`, `Content-Type: application/json; charset=utf-8`. Newman reported this call at 10.74 kB. | GetBookingIds' example is a JSON array and **200**. The list call kept returning JSON when I asked for XML. |
| B-006 | `PUT /booking/796` with `Authorization: Bearer <the token from POST /auth>` and no cookie | **403**, body `Forbidden`, `Content-Type: text/plain; charset=utf-8` | UpdateBooking documents Cookie and Basic. It does not document Bearer. |
| B-007 | `PUT`, `PATCH`, and `DELETE` on `/booking/1` with no auth, and the same calls with cookie `token=invalidtoken123` | **403**, body `Forbidden` | The apidoc describes the auth headers and does not include a 403 example. Every unauthenticated or bad-token mutation in the suite returned 403. |

`GET /booking/999999999` and `GET /booking/abc` both returned **404**, body `Not Found`, `Content-Type: text/plain; charset=utf-8`. No stack trace.

---

## 3. Defects

These are cases where the server answered **500** with a plain-text body, or stored input that a booking API would normally reject. The suite's assertions allow 500 on the three create failures so the run stays green while the behaviour is still visible in the report. The test titles now say that. An earlier title claimed the missing-field call was not a 5xx response; the call was a 500, and I renamed the test to match the assertion.

**DEF-001 — Medium**
- **Title:** `POST /booking` without `firstname` returns 500
- **Request:** JSON body with `lastname`, `totalprice`, `depositpaid`, and `bookingdates`, and no `firstname`
- **Response:** **500 Internal Server Error**, body `Internal Server Error`, `Content-Type: text/plain; charset=utf-8`, 7 ms
- **What I expected from a validating API:** 400 with a field error
- **What I checked:** the body does not contain `stacktrace` or `exception`. It is only that one sentence.
- **Evidence:** Newman request "POST /booking — Missing Required Field (firstname)"

**DEF-002 — Medium**
- **Title:** Wrong JSON types on `POST /booking` return 500
- **Request:** `firstname` as a number, `lastname` as a boolean, `totalprice` as the string `notanumber`, `depositpaid` as the string `yes`, dates `not-a-date` and `also-not-a-date`, `additionalneeds` null
- **Response:** **500**, body `Internal Server Error`, `text/plain`, 5 ms
- **Evidence:** Newman request "POST /booking — Wrong Data Types"

**DEF-003 — Medium**
- **Title:** `POST /booking` with `{}` returns 500
- **Response:** **500**, body `Internal Server Error`, `text/plain`, 6 ms
- **Evidence:** Newman request "POST /booking — Empty Body"

**DEF-004 — Low**
- **Title:** A 1006-character `firstname` is stored
- **Request:** `firstname` of 1006 `A` characters, other fields valid
- **Response:** **200**. Booking id **803**. The response `firstname` was 1006 `A` characters, the same string I sent.
- **Evidence:** Newman request "POST /booking — Very Long String in Name Field". I deleted 803 after the run.

**DEF-005 — Low**
- **Title:** `POST /booking` stores names that include `<`, `>`, `&`, quotes, and punctuation
- **Response:** **200**, booking id **804**:

```json
{"firstname":"Test<>&\"';","lastname":"Special!@#$%^*()","totalprice":50,"depositpaid":false}
```

- The characters came back as sent. The body had no stack trace.
- **Evidence:** Newman request "POST /booking — Special Characters in Name". I deleted 804 after the run.

---

## 4. Other observations from the same Newman run

**OBS-001.** Successful auth returned **200** and a JSON object whose only field was `token`, a non-empty string, `Content-Type: application/json; charset=utf-8`. The five failure calls in section B-001 all returned the same `{"reason":"Bad credentials"}` object. The API did not tell me whether the username or the password was the problem.

**OBS-002.** `GET /booking` with `Accept: application/json` returned **200**, `Content-Type: application/json`, and a non-empty array of `{bookingid: number}`. Newman reported that call at 10.71 kB. The array included `bookingid` 1.

**OBS-003.** After the cookie update and the partial update, Basic auth replaced the booking with `BasicAuthFirst` / `BasicAuthLast` / `totalprice` 175. The Bearer call that followed returned 403 and a `Forbidden` body, not a booking. `DELETE` of 796 then returned 201, and `GET` returned 404, so the booking was still there to delete after the Bearer call.

**OBS-004.** Ping and a successful delete share the status **201**, the body `Created`, and `Content-Type: text/plain; charset=utf-8`.

**OBS-005.** On an earlier run the same day, `POST /booking` returned booking id **4847** and `GET /booking` had a JSON body of 62,180 bytes. On the final run, create returned **796** and the list call was 10.71 kB, with low ids including 1. The shared dataset changed between those two runs. I am treating the final run as the one this file describes.

---

## 5. Requests I sent outside the collection

I sent these one at a time on 10 December 2026, then deleted any booking they created. They are not assertions in the suite.

| Request | Response |
|---------|----------|
| `GET /booking/{id}` on a booking I had just created, with no `Accept` header | **418**, body `I'm a Teapot`, `text/plain` |
| Same booking, `Accept: */*` | **200**, JSON booking, `application/json` |
| Same booking, `Accept: application/xml` | **200**, an XML `<booking>` document, `Content-Type: text/html; charset=utf-8` |
| Same booking, `Accept: text/plain` | **418**, body `I'm a Teapot` (this one is also in the suite) |
| `GET /booking` with no `Accept` header | **200**, JSON array |
| `GET /booking/999999999` with no `Accept` header | **404**, body `Not Found` (not 418) |
| `GET /booking/0` and `GET /booking/-1` with `Accept: application/json` | **404**, body `Not Found` |
| `POST /auth` with `{"username":"","password":""}` | **200**, `{"reason":"Bad credentials"}` |
| `POST /auth` with a `text/plain` body | **200**, `{"reason":"Bad credentials"}` |
| `GET /auth` | **404**, body `Not Found` |
| `POST /booking` with `totalprice` `-1` | **200**, and the returned `totalprice` was `-1` |
| `POST /booking` with `checkin` `2026-12-10` and `checkout` `2026-12-01` | **200**, and both dates were stored as sent |
| `POST /booking` with `totalprice` `10.5` | **200**, and the returned `totalprice` was `10` |
| `POST /booking` with `bookingdates` null, and another with `bookingdates` omitted | **500**, body `Internal Server Error` |
| `DELETE /booking/999999999` and `DELETE /booking/0` with a valid cookie token | **405**, body `Method Not Allowed`, `text/plain` |
| `DELETE /booking/999999998` with no auth | **403**, body `Forbidden` |

The 405 is the one I want to remember. A valid token does not turn a missing id into a 404 on delete. The call is rejected as **405 Method Not Allowed**. The same delete without a token is **403**, so the auth check runs first.

The `10.5` → `10` result is silent truncation. I sent a JSON number with a fraction and the booking I got back had the integer 10.

---

*Observed against https://restful-booker.herokuapp.com on 10 December 2026. HTML report: `reports/newman-report.html`.*
