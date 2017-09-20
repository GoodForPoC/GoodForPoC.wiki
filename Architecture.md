> This document serves as a living representation of what goodforpocin.tech's
> infrastructure can look like. This was last updated 2017-09-19 08:44:37 PDT.

### Backend Infrastructure

The API that the client service will be communicating with will be done in Ruby with Sinatra as the framework of choice. Redis will be used as a caching for more idempotent requests. The data store of choice will be PostgreSQL.

#### Modeling

The data for GoodForPoc can be represented as follows. [See it as a chart on Sketchboard](https://sketchboard.me/VAFHP1lgrOJW#/).

##### Industry

Represents an industry that a company can affect or have influence in.

###### Attributes

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | string | The display name of the sector |
| `slug` | string | The slug to use for short URIs. |
| `description` | string | The Markdown formatted blurb about this industry. |
| `image_uri` | string | The URI to the image used to represent this industry. |

##### Company

Represents a listing for a known company that one person might write a review for.

> This has a join table for industry and regions.

  - `company_regions`
  - `company_industries`
  - `company_attributes`

###### Attributes

| Name | Type | Description |
| ---- | ---- | ----------- |
| `name` | string | The name of the company. |
| `slug` | string | The slug to use for short URIs. |
| `large_icon_uri` | string | The large form of the image to use for the company |
| `small_icon_uri` | string | The smaller form of the image to use. |
| `description` | string | Markdown blurb of the company’s description |
| `website_uri` | string | The website of the company. |
| `body_how_to_apply` | string | Markdown body about how to apply. |
| `body_hiring_process` | string | Markdown body about hiring. |
| `body_next_steps` | string | Markdown body of next steps. |
| `body_insurance_of_happiness` | string | Markdown of insurance of happiness.|
| `geo_lat` | float | Latitude of company’s HQ |
| `geo_lng` | float | Longitude of company’s HQ |
| `size` | | |

##### Region
TBA

##### Attribute
TBA

TODO: Add jazz for user model. Consider using Auth0.
