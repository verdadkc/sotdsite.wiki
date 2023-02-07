## Design Philosophy

The sotd.fun (SF) site is an exercise in designing a user workflow. Different users will have different preferences so the ideal would be to allow users to specify their preferences.

A common way websites do this is to have users authenticate with the site and then store user preferences by userID, generally in a database. This makes sense for large commercial sites, but it strikes the author as egregiously complicated and expensive to implement for the purposes of SF. Fortunately there is another way: url parameters and browser bookmarks. 

## A specific illustration____
_Please note that this is being written in advance of the feature release. If you still see this caveat, feature is not yet released to the SF site. You can however try it on the test site._

The SF site presents the user with a sequence of choices among shaving product categories. In the initial release, SF choose a particular fixed order.  Some users asked whether a different order might be possible.  That seemed like an excellent idea. Done. 

Here's how to do it.  The idea is to encode your choice as a string, and pass that string to the site via the url.  Let's drill down.
Right now the site contemplates six product categories: 'brush', 'lather', 'razor', 'blade', 'postshave', and 'moar postshave'. First we want to represent each category by a single character, as follows.

* L designates lather
* R designates razor
* B designates brush
* b designates blade
* P designates postshave
* M designates 'moar postshave'

Notice that uppercase vs lowercase matters.

Suppose you would like the product order to be [razor, blade, brush, lather, postshave, moar postshave]
Then the string you need is **RbBLPM**.

The way you pass that choice to the site is to use the url https://sotd.fun/?order=RbLPM 
For now try it on the test site: https://devsotd.nfshost.com/?order=RbLPM 

Another example. Suppose you are a minimalist: razor, brush, and lather suffice for you. Then maybe you want https://sotd.fun/?order=RBL, or 
https://devsotd.nfshost.com/?order=RLb if using the test site.

If you want to specify order this way it would be tedious to type the order parameter every time. Just bookmark it and you're good. 

Play around with forming your own order strings, you won't break anything.





