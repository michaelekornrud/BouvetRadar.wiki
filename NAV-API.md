# NAV API
The content in this page is based on the [API information](https://navikt.github.io/pam-stilling-feed/#api-specification) presented by NAV and the [SwaggerUI](https://pam-stilling-feed.ekstern.dev.nav.no/swagger) Open API specifications.

The API provides a feed of job vacancies in Norway. NAV’s Job Database contains a majority of all publicly advertised job vacancies in Norway. The feed sees ads for years back in time, however an ad stays active for maximum 6 months, therefore the feed will contain a large number of inactive ads. Consumers are responsible for keeping their data up to date by subscribing to the feed, with extra consideration for not exposing contact information for inactive vacancies.

It's worth noting that an ad in NAV can never be active for more than 6 months, so it’s no point in downloading older ads.

## Accessing the feed
### Authentication
The NAV API can be used with either a public key or a private key.
- The public key is accessed through "[https://pam-stilling-feed.nav.no/api/publicToken](https://pam-stilling-feed.nav.no/api/publicToken)"
- The private key can be received by sending an email to [nav.team.arbeidsplassen@nav.no](mailto:nav.team.arbeidsplassen@nav.no) with the following info: Identifier (e.g., company name), contact email, contact phone number, contact person.

All requests need to be authenticated using the HTTP bearer authorization header.

### Endpoints
#### Feed
`https://pam-stilling-feed.nav.no/api/v1/feed`

Returns first page of the feed by default. Contains info about the page and all items on the page, along with general info on each item. Example snippet of running a feed request:

<img width="800" height="350" alt="image" src="https://github.com/user-attachments/assets/1ddb3f8a-b7aa-4545-9892-2ea2686a24a1" />

##### Param last
If query param `last` is provided, the last page is returned (the last page appears to always only have one ad).

##### Headers
`If-Modified-Since` can be added as a header key. The corresponding value is a date-time in the RFC-1123 format. Any ads edited _after_ that time (second-specific) will be listed in the response. An example of a time is `Tue, 21 Oct 2025 06:01:00 GMT`. It appears that the request only works with GMT. The time in the `sistEndret` field however uses the local time zoe. This means that if setting the search from a CET og CEST (summer time), the time in the request needs to be modified to match the corresponding GMT.

_According to the docs it should also be possible to use `If-None-Match` (presumably as a header key), but for the moment we haven't managed to make this work._

##### Feedpage
An alternative is to add the `feedPageId` as an endpoint to the request above: `https://pam-stilling-feed.nav.no/api/v1/feed/{feedPageId}`. This makes it possible to request specific pages other than the first/last page. The `feedPageId` is found when running a feed request. The response to the request will contain a field `next_id`. The value for `next_id` is then the value you enter for `feedPageId`. The same value can be accessed in the header under field `etag`. An alternative is to use the field `next_url` which contains the full request needed to fetch the next page.

#### Feedentry
`https://pam-stilling-feed.nav.no/api/v1/feedentry/{entryId}`

Returns all data on specified ad. The `entryId` of an ad is found in the result of a feed request, where each item in the `items` field contains an `id` field. This is the value used for `entryId`. It is also possible to use the `url` field of the item, which contains the full request needed to fetch the data on the ad.

Snippet of the result when sending request `https://pam-stilling-feed.nav.no/api/v1/feedentry/386a96c1-9124-4a12-8178-e9aaeb8bd533`, where `386a96c1-9124-4a12-8178-e9aaeb8bd533` is the `id` of an _active_ add:

<img width="2200" height="600" alt="image" src="https://github.com/user-attachments/assets/c135144b-8b06-4cc5-a008-c3aed5c599f9" />

For an _inactive_ add, only the id, last modified and status fields are returned:

<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/66e7ea81-7b12-4212-8b9b-4cc2c52a35fb" />

## Using the response
### Notes
While testing the API we have discovered certain aspects with the response that need to be taken in to account:
- Although an item may have `status=ACTIVE` in the result received from a feed request, when sending a feedentry request with the item's id, the response of the feedentry request may tell you that the ad has `status=INACTIVE`.
- In the `items` field in the response from a feed request, there may be items that contain exactly the same info, besides the `sistEndret` field. Meaning that the items point to the same `id`. [[1]](#rep-step-1)
  - It may also be that neither of the `sistEndret` fields in the items list match the `sistEndret` field in the feedEntry response. [[2]](#rep-step-2)

### New requests
As explained in the [Endpoints](#endpoints) section, the response from a feed request can be used to send new requests (either with `feed/{feedPageId}` or `feedentry/{entryId}`).

## Reproduction steps:
<a name="rep-step-1"></a>
[1] `https://pam-stilling-feed.nav.no/api/v1/feed/`, with `If-Modified-Since = Tue, 21 Oct 2025 06:01:00 GMT`. There are two items with the same `title` "_Kontaktlærer på Vardåsen skole_". Only difference is 1s and 10ms in the `sistEndret` value.

<a name="rep-step-2"></a>
[2] `https://pam-stilling-feed.nav.no/api/v1/feedentry/5182afa7-b295-4316-ba5e-05756a11644e`. The entry that the items in [1] pointed to. Here the `sistEndret` value is again different.