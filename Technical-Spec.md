This document explains the technical aspects of how the game is structured & created.

# Explanation of tech stack choice
The game was written with a view to learn threading & concurrency aspects, as well as desktop programming in Java.
Thus, the tech stack is limited to Java. Where possible, I use external libraries, but I also remain on the look out for when the libraries become first class Java features, in which case I aim to use the Java features.

## Why Swing? Why not JavaFX?
Because when I started the project, Swing was the only one available. JavaFX is newer, but I haven't learnt it yet. Since this project is for me to learn, I'll switch to JavaFX when I learn it :)

## Why not web?
When I began this project, the web was just 1 chapter in school among many desktop chapters :) So I thought I can create this project to learn desktop programming. But over the years, as the web grew, I did think I should migrate this to web, but later decided against it as I could still focus on learning threading & concurrency aspects. So for now, it will be desktop, and if I have time, I will migrate to web once basic gameplay is completed.

# Ease of installation aspects
Because one of the goals as per the Functional Spec is ease of installation & distribution, we run up against the problem of distribution & capturing the administration area changes.

## Distribution challenges
Currently, the thinking is to distribute the app as a jlink image.

## Administration area challenges
In order for the game to be widely usable with the least amount of installation required, we can use XML files (which are human-readable as well as computer-processable) which we bundle along with the game. This section describes what files will exist & how each file’s XML structure is.

All XML files are stored in the `data/` folder.

### Section XML
Each section is described using an XML file, whose structure is as follows:
```xml
    <section mps=”” home-station=””>
        <stations>
            <station code=”” name=”” distance-from-home=”” no-of-tracks=”” no-of-platforms=””/>
        </stations>
        <trains>
            <train number=”” name=”” day-of-arrival=”” direction=”” section-entry-time=”” section-leaving-time=”” />
        </trains>
    </section>
```

The `<section>` tag describes the entire section. The `mps` attribute is the maximum permissible speed of the section expressed in km/hr.

For all the stations in a given section, the `<section>` tag contains multiple `<station>` tags, inside the `<stations>` tag. One of these stations must be the home station for the section, and that station’s code must be specified in the `home-station` attribute of the `<section>` tag.

Each `<station>` tag contains a `code` attribute (which is the station code), a `name` attribute (which is the name of the station), a `distance-from-home` attribute (which is the distance of that station from the home station of the section), a `no-of-tracks` attribute (which describes how many tracks exist at the station), & a `no-of-platforms` section (which describes how many platforms exist at the station).

The Section Controller game will understand that the section controller’s control starts at the home station and proceeds in ascending order of the `distance-from-home` attribute with the exception of the last station, i.e. the station with the maximum value of `distance-from-home`.

The name of each section XML file is the name of the first station followed by a hyphen followed by the name of the last station. Here, first station should not be the first `<station>` tag immediately below `<section>`, but the home station’s `<station>` tag. Similarly, the last station should not be the last `station` tag, but the station with the maximum `distance-from-home` value.

Some constraints in the section file:
1. Because a section must contain atleast two stations, the `<section>` tag cannot be empty, nor can it contain only 1 `<station>` tag,
1. In a `<station>` tag, the `no-of-platforms` attribute value must be less than or equal to the `no-of-tracks` attribute value,
1. The `distance-from-home` attribute of the home station specified in the `section` tag must be zero.

For all the trains that will pass through the given section, the `<section>` tag contains multiple `<train>` tags, inside the `<trains>` tag.

Each `<train>` tag contains a `number` attribute (which is the train number), a `name` attribute (which is the name of the train), a `direction` attribute (which is the direction of travel of the train in the station – this is used to determine if a train is travelling towards the home station or away from the home station), a `day-of-arrival` attribute (which is the day of the week that the train enters the section), & `section-entry-time` & `section-leaving-time` attributes (which describe the time of day when the train enters/leaves the section).

The value of `day-of-arrival` attribute is “Daily” for Daily trains. For non-daily trains, the value must be “M” for Monday, “Tu” for Tuesday, “W” for Wednesday, “Th” for Thursday, “F” for Friday, “Sa” for Saturday, & “Su” for Sunday, if the trains enter the section on those days. Any other values are invalid. Combinations of these days can be specified using comma-separated values, eg: “M,F”. Such combinations cannot have “Daily” in them – if they do, it is an invalid value. Eg: “Daily,F” is invalid.

The value of the `direction` attribute can only be one of “TowardsHome” or “AwayFromHome”. Any other values are invalid.

The `section-entry-time` & `section-leaving-time` may appear to be unnecessary, since each train will also have its own XML file that lists the stations it stops at on the section. However, they may be situations where a train travels through a section, but does not stop at any station on the section. In such cases, the only way to identify that such a train exists & is scheduled to travel through the section is through these attributes.

One implication of having all trains on the section listed inside the `<trains>` tag for that `<section>` is that some trains which can potentially be in a section entry station may not be known purely from the data in the `<trains>` tag. Consider two sections, A-B & B-C. Here, A, B & C are major stations with several minor stations in between. If the user is playing on section B-C, and B has a train departing from it towards A, then the Section Controller game will never know about it, because A-B & B-C sections are separate XML files. This will also mean that the game is not “real” as in real-life. This implication can be left as-is for now. Future versions of the game will fix this.

### Trains XML
The `<trains>` tag in the section XML we saw before only lists those trains that pass through the section. However, it does not list which stations within a section the train stops at, as well as the arrival & departure timings for each stop. Thus, we must also have an XML that lists which trains stop at what stations on the section.

This XML is present in a separate file, whose name is the train number for that train. The XML structure is:
```xml
    <train number="" name="">
        <stops>
            <stop code=”” name=”” arrival-time="" departure-time="" originating-station="true" terminating-station="true"/>
        </stops>
    </train>
```

The `<train>` tag has a `number` and a `name` attribute, which store the train's number & name respectively. Because a train can stop at multiple stations, each `<train>` tag also has a set of `<stop>` tags,  which decide which of the stations under the section the train stops at.

Each `<stop>` tag has a `code` & `name` attribute, which specify the station code & name respectively. The `<stop>` tag also has a `arrival-time` & `departure-time` attribute, which show the times the train arrives & departs in 24-hour format. If that station is where the train starts its journey from, then the `originating-station` attribute will be set to `true`, otherwise the attribute will not be mentioned at all. Similarly, if that station is the train's final destination, then the `terminating-station` attribute will be set to `true`, otherwise the attribute will not be mentioned at all.

Some constraints in the trains XML file:
1. The station `code` & `name` attributes must match with the values in a corresponding section XML.
1. There can only be one `<stop>` tag for a specific station in a given train's XML.
1. There can only be one of `originating-station` or `terminating-station` set for the `<station>` tag. Both cannot be set on the same `<station>` tag.

Note that this file will not be section-specific. It will contain all the stops for this train across all sections - even if those sections do not yet have their own XML. Thus, when the game loads, it can determine which trains are to be loaded from the section XML, and then query the train XML for the timings at each station on the section.

### Users XML
Because the game also needs to store usernames & their associated scores, we need another XML to capture this information. However, unlike the other XMLs which are distributed along with the app, this XML is created on the user's machine, preferably in the user's `<<home_folder>>/.section_controller`. The game will use this XML to display the list of usernames when logging in, and to capture the user's score.

The structure of the user XML is as follows;
```xml
<users>
    <user name="" score=""/>
</users>
```

The file starts with a `<users>` tag which contains multiple `<user>` tags. Each `<user>` tag represents a username. Each `<user>` tag has a `name` attribute which contains the username, and a `score` attribute which contains the user's score.

# Architecture
This section describes the architecture of the application.

## Game engine & consumers of the engine
The game will be majorly separated into two components: the game engine and the consumers of the game engine. In our Swing app, the UI is the consumer.

Initially, the UI will get the user details, and then trigger the game engine to start. After that, the two components work independent of each other. The game engine will create the required threads and then publish the state of each train every 2 seconds. The UI will simply fetch the game engine state periodically and then update the UI accordingly.

## Train direction
When trains move over the section, their direction is set when the train is first introduced. The direction is one of `TrainDirection` enum values - `TOWARDS_HOME` or `AWAY_FROM_HOME`. As already mentioned in [[Functional Spec]], the home station is on the left of the screen. So trains moving away from the home station towards the right side of the screen are marked as `AWAY_FROM_HOME`, while trains moving from the right of the screen towards the home station on the left are marked as `TOWARDS_HOME`.

While this appears simple, be aware of one complexity that happens for trains beyond the section. Consider this example: let's say a train entered the section from the right, moved towards home, and then exited. Its direction will be `TOWARDS_HOME` throughout, but once it leaves the section, as it is travelling away from home, it will cause confusion when we refer to the direction as `TOWARDS_HOME`, as it is now travelling away from home. This is fine, as otherwise, changing the direction at that point will cause confusion. So to avoid confusion, it's better to think of the direction being determined purely by the direction of travel within the section.

## Distance calculation
When trains move over the section, their distance is calculated at periodic intervals by the game engine, and the `Train` instance is updated by the game engine. Since the train can move over the section in either direction, it follows that a train moving over the section in the direction away from the home station will increase in distance from zero, while a train moving over the section in the direction towards home station will decrease in distance towards zero.

The `Train` instance will have a `distanceFromHome` attribute. Whether the train is moving towards or away from home, the game engine needs to update the current position of the train as the distance from home only. This leads to the following complexity:
1. When travelling away from home, the game engine needs to calculate the time difference in seconds between current time and the time of departure from last departed station. The game engine should multiply this time difference by the speed the train should be at in order to reach the next stop on time. This will give the distance, which should be written into `distanceFromHome`.
2. When travelling towards home, the game engine needs to calculate the time difference in seconds between current time and the time of departure from last departed station. The game engine should multiply this time difference by the speed the train should be at in order to reach the next stop on time. This will give a distance, which the game engine should subtract from the total distance of the section. The resulting value is the actual distance, which should be written into `distanceFromHome`.

The implications are:
1. The train's `distanceFromHome` will be negative if:
    1. the train is travelling in the away from home direction, but it has not yet entered the section.
    1. the train is travelling in the towards home direction, and it has exited the section.
2. The train's `distanceFromHome` will be greater than the maximum distance of the section if
    1. the train is travelling in the away from home direction, and it has exited the section.
    1. the train is travelling in the towards home direction, but it has not yet entered the section.

## Timetable
Every train has a timetable. The timetable is a mapping of all stations on the section to its arrival and departure times. Note that if a train doesn't stop at a station, the timetable will still have a record for that station, but with no time values.

For trains that start within the section, the timetable will only have those stations from which the train starts. For trains that end within the section, the timetable will only have those stations upto which the train ends.

The timetable will also have methods for determining section entry time and section exit time.
1. For any train, the section entry time is the time of arrival at the first station on the section.
1. For any train, the section exit time is the time of departure at the last station of the section.
1. For a train starting within the section, the section entry time is the (time of departure minus 2 minutes) at the starting station.
1. For a train ending within the section, the section exit time is the (time of arrival plus 2 minutes) at the terminating station.

## Signalling
Each station has multiple tracks, and those tracks have 2 signals on either side, for each direction respectively. So a train travelling will need to know which track it's going to enter the station at, and the aspect of the signal at the end of that track. We achieve this through this design:

Each station is represented by the `Station` type. This type will have a `List` of `Track` instances, with each `Track` having two signals. The aspects of these signals are represented using `SignalAspect` enum.

A train travelling through the section will always be monitoring the track assigned for it in the upcoming station, and the aspect of the signal on that track. Thus, both tracks & signal aspects are `Observable`s, and the train will register as an `Observer` for both of these. Once the train crosses the station, it will deregister as an `Observer` of both, and register as an `Observer` for the next station's track & signal aspects.

Why should the train register as an `Observer` for the track also? Because the train needs to know which signal it needs to monitor, and that signal will vary based on the track the section controller allocates for it. The section controller may change the track for the train at any time before the train actually enters the station - so the train needs to monitor which track is assigned for it, and in case of a change, the train needs to deregister for the older signal and register as an `Observer` for the newer signal.

When the aspect is green, the train will continue at MPS.
When the aspect is amber, the train will drop to half-MPS, and continue without stopping. Note that the train will drop to half-MPS only at 300m or immediately after coming within 300m from the upcoming station.
When the aspect is red, the train will begin its process to stop through these stages:
1. At 2km or immediately after coming within 2km from the upcoming station, the train will drop to half-MPS.
1. At 1km or immediately after coming within 1km from the upcoming station, the train will further drop to half of half-MPS.
1. At 300m or immediately after coming within 300m from the upcoming station, the train will further drop to a speed of 5kmph.
1. At 30m or immediately after coming with 30m from the upcoming station, the train will come to a stop.
> At any point in the above stopping sequence, if the signal changes to amber or green, the train will go back to half-MPS or MPS, respectively.
If after coming to a complete stop, when the signal changes to green or amber, the train will proceed at MPS or half-MPS, respectively.

What happens if after the signal, the point is not set correctly for the train to continue on? Currently, we don't have the concept of accidents, so we won't treat this as an error - the train will simply continue.
