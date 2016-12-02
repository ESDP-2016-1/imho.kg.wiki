Для того чтобы тестить свои app, нам нужно настроить app для тестов.

#1 В первую очередь надо добавить нужные нам гемы в Gemfile  


group :test do  
  gem 'rspec-rails'  
  gem 'database_cleaner'  
  gem 'cucumber-rails', :require => false  
  gem 'launchy'  
  gem 'selenium-webdriver'  
  gem 'poltergeist'  
end  

разберем их по частям

