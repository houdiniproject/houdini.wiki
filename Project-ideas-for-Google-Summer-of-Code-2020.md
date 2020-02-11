# Google Summer of Code project ideas:

Please do join us on [Zulip](https://houdini.zulipchat.com). Each of these projects has already a mentor, and most have a "beta-tester" not for profit that will bring the end user perspective.

If you want to work on something but don't find it there (eg. bitcoin?), feel free to suggest it in our chat, we are open to new ideas and if we can find a mentor willing to take on your project, you will make it happen!

These project ideas are not detailed enough in this document. It's on purpose, one of your goal as a student is that you understand better the need and help specify it. We will work together (and some projects have already a longer specification or even a prototype), but you will need to actively reach out to the community and shape the project together based on your existing skills and experience.

## New donation widget using React

Currently the donation widget for Houdini uses a custom, difficult to use Javascript framework. This makes improvements to the donation widget extremely difficult. 

The student will be expected to rewrite the donation widget using React. Part of the work of the project is meeting with community members to fully define the requirements of the widget, but featurewise, we can "simply" clone the [existing widget](https://cc.wemove.eu/nonprofits/5/donate?locale=en) .  

As per our standard, it will use React Hooks and the Material UI React Library.

## A/B testing of widgets

A lot of tiny differences can have a big impact. What default amounts to display for instance? $5, 10, 20 and 50? or $3, 10, 42, 100? 
Each fundraiser will have a lot of definitive opinions about it. Your project is to allow to test the two versions and compare. Which one works best? not based on how convincing the arguments of the fundraiser, but on how much real money is given by real users.

Not only will you improve the money raised, but also save hours/days/weeks of discussions about which alternative is better ;)

## Paypal support

So far, we offer stripe (credit card) and sepa (collect the IBAN). Adding Paypal would increase the donations from potential donors that prefer to use Paypal instead of entering their CC. 

## Enable other payment methods on stripe

Stripe allows other payment methods than credit card (some are country specific, like iDEAL in the Netherland or ACH in the US). It will help getting new donations from a different set of countries as well as well as make Houdini useful to different nonprofits in those countries.

## Webhooks/event support

One way to make Houdini more useful is to automate the process of sharing data between different platforms. Right now, there's not a standard way for object changes on Houdini (a payment created, supporter created, payment refunded, etc) to trigger an action. As an example, imagine the usefulness of a new payment in Houdini automatically creating a new payment record in Quickbooks. This project will require collaboration between the student and the community to finalize an useful event model, a way for nonprofit and instance owners to set and manage webhooks and an integration between Houdini and a service. Depending on how fast work is completed, additional integrations can be created.

## Better datavizualisation

They are multiple ways to analyse the donations, the ratio of first donation over time, the average or median amount, if these are new donations or recurring from previous months...
and thanks for dc (d3 and crossfilter), it makes it easy to load all the donations, and filter and aggregate on the client side to let each user see the answer to their questions in real-time
