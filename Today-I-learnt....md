### Share your new knowledge about Ruby, Rails or other good to know things for development with the crowd 

#### 22.11.19
How to Completely reload the db schema: 
`(bundle exec) rails db:migrate VERSION=0 (RAILS_ENV=test/development) && rails db:migrate (RAILS_ENV=test/development)`