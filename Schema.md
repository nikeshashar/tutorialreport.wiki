Welcome to the tutorialreport wiki!

Let's have a think about what the schema for tutorialreport will look like.
What kind of Objects do we want, and how should they relate to each other?

* Tutorial Object
  * ID
  * tutorial_name
  * tutorial_link
  * tutorial_average_score
  * tutorial_description
  * created_at
  * updated_at

* Review Object
  * ID
  * tutorial_name
  * tutorial_score
  * tutorial_comment
  * tutorial_id
  * updated_at
  * tutorial_id

* User Object
  * ID
  * user_name
  * user_email
  * admin?
