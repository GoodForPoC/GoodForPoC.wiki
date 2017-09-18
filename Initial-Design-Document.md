> This is a preliminary document. This is subject to change at any time.

# Backend // Server-Side

This backend will be written using Ruby. We can do a lot of the work using
Sinatra so we don’t use a lumpy framework like Rails. That plus something like
Ember would make this a very interesting project.

## Data
There’s a few models we’d like to capture:
   • Sector
      ◦ name
      ◦ description
   • Company
      ◦ insuranceOfHappiness
      ◦ nextSteps
      ◦ hiringProcess
      ◦ howToApply
      ◦ location
      ◦ website
      ◦ description
      ◦ title
      ◦ icon
   • Attribute
      ◦ type (benefit, perk)
   • Size
      ◦ type (tiny, middle, large)

## Authentication

We can’t handle the act of doing a submission of a query for the survey - that
has to remain completely anonymous. We would be tracking information about the
user’s behaviors but we should make this something that can opt-out of and very
visible (at least the more identifying parts of it).

For the administrative team like Catt, Amelie and I, we’d need to able to log in
and check out the administrative view of parsing the results and working with
that. I think for this, we can have it authenticate against Slack and then
select the users from this team that are allowed to view the data. That and
perhaps using something like Clef/Authy.

## Frontend
We’ll be building an Ember/React (doesn't matter really) application that
serves to the client users for viewing the whole project and its pages.
If we could, I’d want to port the pages directly from Markdown into Ember
and have those pages spat out as HTML.

TODO: Check if we can use Markdown as raw HTML page structure.

We’ll also be working on implementing the UX for the administrative view of
parsing results and the likes.