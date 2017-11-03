In this blog, I'm going to highlight ways in which you can improve the performance of your own sites.
# 1. Reduce round trip time (RTTs)
 
Your browser currently has to ask the server for each element, one at a time. Your logo, then each of the images, then your CSS stylesheet.
 
The time it takes to receive it is one round trip.
 
The more round trips you have to make, the longer it takes the entire website to load. It’s like packing up your car with boxes, and moving them to a new house.
 
The more boxes you’ve got, the more round trips you’ve got to make. The solution? Cut down the amount of boxes you’re taking.
 
Reduce the amount of elements your server has to send down the tunnel. Fewer images, less code, fewer plugins.
 
 
# 2. Enable compression on your website
 
Unfortunately, it’s not just the number of boxes. It’s how heavy they are. If all of your elements are big and heavy, it’s going to take up a lot of space in your tunnel. They’ll also move slower. It’s like lorries building up. Each full of heavy boxes.
 
Luckily, you can compress your website and everything on it. Using a tool like Gzip. (It’s recognized by 90% of browsers. – That’s pretty much everyone except a few stragglers still using Internet Explorer 4.)
 
The chunkiest parts of your site are the images, HTML, CSS, and Javascript. By compressing them, you can reduce the average ‘weight’ of your site while it transfers.
 
Fun fact: The average weight of a website is 2MB, but it’s growing larger every year.
 
 
# 3. Optimize your images
 
Images are usually the weightiest part of any website. They’re the biggest, fattest, slowest loading element.
 
Start by cropping them down to the exact size you need them. Don’t upload enormous images, and scale them down in the HTML. Just upload them at the right size.
 
Also, compress your images before uploading. If you are using WordPress, plugins like WP Smush could cut down the image size by a great 80%!
 
 
# 4. … Or make sprites
 
A sprite is one single image that contains lots of little images. It’s great for sharing buttons or other image elements.
 
Now, your website just needs to make one request, rather than ten separate ones. You can then use CSS to choose which parts of the image are displayed where.
 
 
# 5. Trim your code
 
HTML is dense and heavy. It’s also incredibly repetitive. CSS is a little more streamlined, but lots of it is redundant.
 
It’s time to go through your code with a fine tooth comb and get rid of all the unnecessary bits.
 
If you’re using a template from WordPress, Tumblr etc, then there is probably loads of code you’re not using. These templates are set up to give you lots of options for functionality. But most of us don’t need it all.
 
Be ruthless!