If you’re someone who is only just getting their feet wet with AngularJS development, you’ll eventually reach a point where you can’t learn much more without data to manipulate. You’ve probably realized trying to learn Angular while also learning to write an API and a database can be quite a headache. So, how do we get working data without taking the focus away from learning Angular?
Let’s take a simple example: your app has users and you want to display their name and maybe some additional info about them. You don’t have a database or API, but you still want to flesh out the business logic. With Angular Services and JSON data, we can totally make this possible. Let’s start with the JSON data.


# Your JSON Data
There are plenty of ways to implement data into your Angular services — some open source and others not so much. For the sake of simplicity, this tutorial will use static JSON files. Here is an example of some mock user data you might want to include in your app:

```
[
    {
        “name”: “Andrew Owen”,
        “age” : “26”,
        “eyeColor” : “blue”
    },
    {
        “name”: “Susan Que”,
        “age” : “45”,
        “eyeColor”: “hazel”
    },
    {
        “name”: “John Doe”,
        “age” : “45”,
        “eyeColor”: “brown”
    }
]
```
