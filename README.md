# Comprehensive-Simple-Ruby-Dynamic-Greeter-Web-Application-Developed-Using-The-Sinatra-Framework-With-Interactive-Routing-And-Customized-User-Greetings-
# ----------------------------------------------------------------------------------------
# This project is a comprehensive demonstration of building a simple yet interactive
# web application using the Ruby programming language and the Sinatra framework.
# It features a homepage, an about page, and a dynamic greeting route that generates
# customized responses based on user input. This application highlights the following:
#   - How to set up and run a lightweight Ruby web application
#   - How to define multiple routes and handle HTTP requests with Sinatra
#   - How to pass parameters dynamically through the URL to generate personalized content
#   - How Ruby’s syntax and Sinatra’s simplicity make it easy to create maintainable code
#
# Project Goals:
#   ✔ Demonstrate Ruby’s practical use in web development
#   ✔ Introduce dynamic routing and interaction with parameters
#   ✔ Provide a beginner-friendly structure for new Ruby developers
#   ✔ Deliver a professional yet simple application suitable for GitHub portfolio projects
#
# To run this project:
#   1. Install Sinatra with: gem install sinatra
#   2. Run the application using: ruby ruby_web_app.rb
#   3. Visit http://localhost:4567 in your browser
#
# ----------------------------------------------------------------------------------------

require 'sinatra'

# Homepage
get '/' do
  <<-HTML
  <h1>Welcome to the Comprehensive Ruby Dynamic Greeter Web Application 👋</h1>
  <p>This project demonstrates a lightweight web app built with <b>Ruby</b> and the <b>Sinatra Framework</b>.</p>
  <p>Explore the following pages:</p>
  <ul>
    <li><a href="/about">About Page</a> – Learn more about this project</li>
    <li><a href="/hello/YourName">Greeting Page</a> – Get a personalized greeting</li>
  </ul>
  HTML
end

# About page
get '/about' do
  <<-HTML
  <h1>About This Project</h1>
  <p>This project is called:</p>
  <p><b>"Comprehensive-Simple-Ruby-Dynamic-Greeter-Web-Application-Developed-Using-The-Sinatra-Framework-With-Interactive-Routing-And-Customized-User-Greetings-"</b></p>
  <p>It is designed to showcase how Ruby can be combined with Sinatra to build a clean,
  professional, and interactive web application.</p>
  <h2>Key Features:</h2>
  <ul>
    <li>✅ Ruby and Sinatra integration</li>
    <li>✅ Multiple routes (home, about, dynamic greeting)</li>
    <li>✅ Dynamic user input handling via URL parameters</li>
    <li>✅ Beginner-friendly structure with professional naming conventions</li>
  </ul>
  HTML
end

# Dynamic greeting route
get '/hello/:name' do
  name = params[:name].capitalize
  <<-HTML
  <h1>Hello, #{name}! 👨‍💻</h1>
  <p>Welcome to the Comprehensive Ruby Dynamic Greeter Web Application.</p>
  <p>This page was dynamically generated based on your input using the Sinatra framework.</p>
  HTML
end

# Run with: ruby ruby_web_app.rb
# Visit: http://localhost:4567
