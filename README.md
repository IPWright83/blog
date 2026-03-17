# To animate, or not to animate?

I love data visualisation and have spent countless hours looking at charts from different vendors, BI tools & coding libraries and one of the things that really bothers me is around animations on charts. There seems to be a whole mix of implementations around this area, charts that don't animate at all, some which do so badly and a few that do it right.

It's worth discussing why animations are important, and also **when** they are important. If you have a chart appear on a page from nowhere when you first load, any animations here are generally what I'd call "fluff". They're introduced to try and make the chart look nice (which is great!) but don't add a huge amount of value like the example below. For static charts too, that never update they are somewhat unncesssary.

![Image](https://github.com/user-attachments/assets/c069adf7-4194-41fc-8b67-5d67dbde3d6a)

## Animations for data changes

Where animations come into their own, is when we look at changes to the data being presented. Simply re-loading a chart with fresh data with no animations can be overwhelming. It can be difficult for you to visually process exactly what has changed for non-trivial graphs, especially if there is any sort of loading delay, a phenonmon known as [Change blindness](https://en.wikipedia.org/wiki/Change_blindness). The example below is a fairly simple chart - can you hold an image of the chart in your head to work out the before & after changes? This is incredibly hard if you have Aphantasia like me even for a small chart, but what if we had 60 bars?

![Image](https://github.com/user-attachments/assets/856677e9-5061-4ff5-b661-84508174f47f)

By adding in some simple animations we can transition the data between 2 states. This helps maintain the context by keeping of the data before the changes and focuses on the differences which can make it significantly clearer what has actually changed. We remove the "loading" state where we have a blank chart and now each bar animates its height between the old value and new value. You can even compare the improvement in the below gif when it restarts with no animations.

![Image](https://github.com/user-attachments/assets/b311a74f-a582-47e2-8703-0f0233a0b283)

## Animation for filtering changes

If you need to change how the data is being presented then the same principles apply. It's better to try and retain the context in the users head, rather than present them with a whole new chart to understand. Doing so can save a significant amount of effort from the user. Without animations they have to orientate themselves around the new presentation and re-understand what they're looking at, and how it relates to what they were looking at before. Compare for example these 2 images, one without and one with animations.

![Image](https://github.com/user-attachments/assets/4587bbac-e115-4b0c-a5eb-85a7f9fd563b)

![Image](https://github.com/user-attachments/assets/020f3cff-4a6a-4ab0-bc1e-751f3e0527a4)

## Bad animations

### Wrong animations
The problem with animations is they can also be done badly. You can animate the wrong thing, for example I've seen many examples (fortunately they're becoming harder to find now) of column charts which animate bars in from the side of the chart, instead of animating their height from the axis.

![Image](https://github.com/user-attachments/assets/802506de-a554-4a6b-9e58-bb6bb09e94e1)

### Over the top animations
While less common I've also seen a few instances of charts that have gone over the top with their animations. For example adding a bounce effect to the animation completely destroys the benefit of being able to clearly visualise the changes in your data.

![Image](https://github.com/user-attachments/assets/3c3a9430-ffdc-4f80-83fa-1aefc41ac3b1)

### Too noisy

Finally the other thing you can do wrong is have too many animations that can be impossible to follow. By adding in lots of moving elements you completely destroy the context that you are trying to preserve in the viewer's head by overwhelming them. Unfortunately this is much more common still.

![Image](https://github.com/user-attachments/assets/8f694664-1571-4e97-8376-ec7a7d5b99ff)

It is much better to slow everything down, and if neccessary chain the animations together to make things clear. Here's an example of what I think good looks like, slowed down a bit for demonstration purposes with lots of moving parts.

![Image](https://github.com/user-attachments/assets/65e2ab02-d18c-46fb-baa5-6de715f7093b)

## Conclusion

Animations in charts can be incredbily useful, especially for frequently updating or live data where you want to convey the meaning and values of changes in the data. But keep any animations relevant to convey that meaning, they should have a purpose and not be added in arbitrarily. Additionally where possible you should respect accessiblity, taking into account reduced motion preferences to ensure all your audience can read your visualisations clearly.

If an animation doesn’t help the viewer track change, it’s noise.


