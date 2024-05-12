## Intro
Unexpected behavior can can have a multitude of reasons. One of the reasons is another active addon due to compatibility issues. This topic will explain in a couple of steps how you find said addon.

## Scene
Let's first draw the scene before we start to use as an example. See the screenshot below. On the screenshot you see a list of 18 addons. These addons will be used to explain how to find the addon causing the unexpected behavior. We will use `Kaliel's Tracker` here as the one that needs to be found as Krowi's Achievement Filter has integrations with it which can cause unexpected behavior.

![image](https://github.com/TheKrowi/Krowi_AchievementFilter/assets/22818581/4ff34d15-86ff-4530-a984-452b90dedf0b)

## Steps
We will start with a clean slate.
1. Disable all addons
2. Enable only `Krowi's Achievement Filter` ([image](https://github.com/TheKrowi/Krowi_AchievementFilter/assets/22818581/7981827b-a6af-48a5-bb41-9005c8394f92))
3. Reload (type `/reload` in the in game chat window)
4. Check if you still have the error
   1. If you still have the unexpected behavior, go to [Reporting](#reporting)
   2. If you do not have the unexpected behavior, go to step `5`
5. Next to `Krowi's Achievement Filter`, also enable `Krowi's Achievement Filter - TooltipData` ([image](https://github.com/TheKrowi/Krowi_AchievementFilter/assets/22818581/77514002-da8d-4b92-8a36-06405396d543))
6. Reload (type `/reload` in the in game chat window)
7. Check if you still have the error
   1. If you still have the unexpected behavior, go to [Reporting](#reporting)
   2. If you do not have the unexpected behavior, go to step `8`

We now know Krowi's Achievement Filter is working fine without the interference of any other addons. Troughout the next steps, `Krowi's Achievement Filter` and `Krowi's Achievement Filter - TooltipData` will remain enabled.

8. Enable the first half (50%) of the addons in the list ([image](https://github.com/TheKrowi/Krowi_AchievementFilter/assets/22818581/d40c3462-91bf-40fb-bc30-30273443e384))

## Reporting
Open a new ticket [here](https://github.com/TheKrowi/Krowi_AchievementFilter/issues) and explain what is happening; your part of the troubleshooting is done