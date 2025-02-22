# Introduction
The game is called Section Controller.

In railway parlance, a _section_ is that part of a railway route that exists between any two stations. The two stations may be consecutive or they may have multiple stations in between them. A railway route is said to be made up of one or many sections.

A _Section Controller_ is one who controls a section. The Section Controller (herein referred to as _SC_) ensures that no trains collide with each other. The SC does this by ensuring that there is sufficient “gap” between two trains, and that the paths taken by trains do not end in collisions. The SC also decides which train should go on which track, which train should go first, whether a late train can overtake an on-time train, etc. The SC also ensures on-time running of trains.

Actually, these decisions are made in collaboration with various railway men, such as the station master, the points man, the loco drivers, the guard, etc. Thus, this game should ideally be a multi-player game. However, initially, the game shall be designed as a single-player game, wherein the SC shall play the various roles. Here, the SC himself shall set the points, change the signals, etc. The game shall later on be made as a multi-player game. Hence for the purposes of this document, only the single-player game is considered now.

# Objectives
The objectives of this game are:
1. To provide a training platform for section controllers,
2. To provide scenario analysis for section controllers, so that they can analyse the impact of new trains on their section, and if required, recommend changes in timings, stoppages, etc.,
3. Point 2 holds for rail enthusiasts too, and
4. To analyse past ‘mistakes’ if necessary. That is, if a section controller handled a train in a particular situation in a particular manner, but later on realizes/feels that it could have been handled in a different manner so that the trains are on time, then he can use this game for verifying his intuition.

# Scores
All players need to have a username, so that scores can be matched against players.

_Scores?_ Oh yes, scores. The user shall be given 100 points when he first creates his username. The score will decrease/increase depending upon whether the train arrives late/early at _every_ station on the section.

## When does the score decrease?
At every station on the section, if the train arrives later than it should have, then the score decreases.

> Note that the user is not penalized for the train entering the section late. The user is only penalized for making the train more late. This also means that if the train arrives at a station with the same time lag as it had when entering the section, then the user is not penalized at all. In such a case, the train is considered ‘on-time’.

## When does the score increase?
At every station on the section, if the train arrives earlier than it should have, then the score increases.

The points decreased/increased are proportionate to the number of minutes the train was made late/early. For every minute that the train was made late, 10 points are to be deducted. For every minute that the train was made early, 10 points are to be added.

## Example of score calculation
Consider a train that entered the section on time. It has 2 stops on the section, after which it will leave the section. At the first stop, the train is late by 5 minutes, but at the next stop, it is early by 5 minutes. Consider that the user's score when the train entered the section is 100. In that case, the score will reduce by 50 points at the first stop, but increase by 50 points at the second stop. Thus when the train leaves the section, the user's score will be 100.

You may argue that the train driver reached early by 10 minutes at the final stop (5 minutes gained over the delay at the first stop, and then 5 more minutes gained over the scheduled arrival time) - thus you might argue that the final score should be 150 (50 points lost at the first stop, 100 points gained at the second stop). But that is not how we calculate scores - we only compare against the scheduled arrival time at each stop, not against the expected arrival time based on the gain/delay at the previous stop. This has an advantage - even though the section controller put effort to bring the train early at the final stop, the train did arrive late at its previous stop. Thus, the penalization for arriving late is "recorded" into the score. If the section controller wants higher scores, he must avoid trains being late at all stops; he can't make a train arrive late at one stop, and then try to gain more points at some other stop by arriving early.

## Another example of score calculation
Consider a train that entered the section late by 15 minutes. It has 2 stops on the section, after which it will leave the section. At the first stop, the train is late by 20 minutes, but at the next stop, it is early by 5 minutes. Consider that the user's score when the train entered the section is 100. In that case, the score will reduce by 50 points at the first stop, but increase by 200 points at the second stop. Thus when the train leaves the section, the user's score will be 250.

Why is this so? Because it is not the section controller's fault that the train entered the section late. It is the fault of the previous section controller. Thus, for score calculation, the comparison is done against the scheduled arrival time + delay when entering the section. Using this calculation, the train is considered late only by 5 minutes at the first stop, and is considered early by 20 minutes at the second stop.

# Game play
As soon as the user logs in, he can go to two areas: game area, or administration area. The game area is where the game is played, the administration area is where the administrative aspects of the game are handled.

A description of each section is given below:

## Game area
The game area is where the user can play the game. This screen appears after the user select his username.

1. A section has a set of stations. Some stations are major stations, while some are minor.
2. For now, the game will only deal with single-line sections. Single-line sections are those where there is only one railway track, and that track is used for trains in both directions. Multiple-line sections will come in future versions.
3. The game area will have a black horizontal line that represents the single-line section. There will be various black vertical lines of a small size drawn on this horizontal line. These are the stations on the section. The home station will be the leftmost station, while other stations will be drawn starting from the home station towards the right. The rightmost station will be the final station of the section.
    1. The stations will be drawn on the section proportional to the real-life distances from the home station.
    2. The stations at the end of each section are called “section entry stations”.
4. On loading the game, the trains running for the next one hour are loaded, and they are rendered onto this line based on the distance they would have travelled at that time from the previous stop.
    1. This means the trains may be directed on the same track against each other, resulting in a possible accident. This is currently ok, as we don't have the concept of "accidents" yet in the game.
    1. The trains are rendered as red vertical lines of a small size drawn on the black section line.
    1. The position of these red lines are updated periodically based on the progress made by trains. Currently, it is suggested that the train positions be updated every 2s.
    1. When loading the trains for the next 1 hour, it's possible that the trains may not be on the section. This leads to these scenarios:
        1. If the train is yet to enter the section, then it's position must be calculated based on the time remaining to the first scheduled stop on the section and a running speed of MPS. Formula: `distance = (first scheduled stop arrival time - current time) * MPS`.
        1. If the train is running within the next 1 hour, but has left the section, then it's position must be calculated based on the time difference from the last scheduled stop on the section and a running speed of MPS. Formula: `distance = (current time - last scheduled stop departure time) * MPS`.
4. Every hour, new trains for the next 1 hour must be loaded into the game.
4. Each section has a “home” station which is where the section controller sits. The section starts from the home station and continues until it reaches another station where another section controller sits.
5. Each section controller has under his control, only that portion of the route that starts from his home station to just before the next home station, but not the next home station. This has two implications;
    1. The section controller can control his home station, all stations on the section but not the next home station, and all tracks in his home station, as well as at each station on the section, but not the tracks at the next home station.
    2. When a section controller wants to send a train into the portion of the track that is controlled by another section controller, the first section controller must confirm with the other section controller before doing so. This is because the first section controller does not have the next station under his control (it is in the control of the second section controller) & in a single-line section, the next signal that the train will face is only at a station, and planning must be done for that train at that station to ensure a safe route is available.
6. Stations are those places where there are multiple tracks. Each station has a set of tracks, some of which may have platforms. Usually major stations are those where all tracks have platforms, while minor stations are those where only a few tracks have platforms and other tracks don’t.
    1. In a single-line section, the only way to make trains in opposite directions cross each other safely is by performing the crossing at a station, where there are multiple tracks.
    2. In minor stations, it is preferable to use those tracks without platforms to route trains that don’t stop at the station. This isn’t a compulsion, but a best practice. The game will not remove points if the user doesn’t follow this.
7. Each station has 1 point at either end which sets the track that a train will take when it enters the station, & when it exits the station.
8. The user can change the points at stations so that trains can be routed through.
9. There is a signal at each end of the station, for each track through the station. The two signals on a track face each other from either end. Thus, for a train entering a station, only those signals on the same track but on the other end of the station are useful. If a train is moving through the station to another station, then the user must set the aspect for the correct signal.
    1. In a single-line section, only stations have signals. This means a green aspect given at a station indicates that the train can move from the current station to the next station without any risk to it.
10. The user can set the signal aspect so that a train can stop/move through the station.
    1. Note that if a train is scheduled to stop, the controller can still give a green aspect. The train will stop for the required duration and then move on.
11. The signal aspects at each station are: Red, Amber & Green.
12. Every section has a Maximum Permissible Speed (MPS) which is the maximum speed any train can travel on the section. No train shall exceed this speed even if it’s late.
13. Trains run on the section. Some trains may be non-stop in the section, while some trains may have scheduled stops at various stations in the section.
14. All trains will have a section entry time & a section exit time. This will help in determining when non-stop trains that travel trough the section must appear in the game. This will also help in determining when trains with a scheduled timetable, but without a scheduled stop at the first station on the section must appear in the game.
15. A train's speed can be determined by both the driver & the section controller. The driver will always aim to be on-time at the next scheduled stop, and hence the driver will drive the train accordingly. The section controller can control the speed of the train by setting relevant aspects of the signals en-route. Here are the meanings of each aspect:
    1. Red: The train shall come to a complete stop just before the signal.
    2. Green: The train can travel at any speed as long as it does not exceed MPS.
    3. Amber: The train can travel at a speed that does not exceed half of the MPS.
    4. The driver will always set the speed of the train based on the aspect of each signal the train crosses.
    5. Note that the user playing the game is taking on the role of the section controller, and hence must set the aspects of each signal correctly. However, there is no user playing as the train driver. The game will do the job of acting as the train driver, and hence it is guaranteed that the train will follow the speeds associated with each signal aspect.
16. A train will always aim to be on-time at its next stop. Thus, the following scenarios apply:
    1. A train will move from the current stop to the next stop only at a speed that will ensure it reaches the next stop at the scheduled arrival time. This means if a train has its route clear till the next stop, it will not try to move fast & reach early.
    2. If a train is late while starting from its current stop, it will still aim to reach its next stop on-time. This means that it will move at a higher speed through the section than it would have if it had started on-time from its current stop. However, the train’s speed shall never exceed MPS, nor shall it exceed the speed associated with the aspect of any signals it just crossed.
    3. If a train is on-time while starting from its current stop, but it had to make a few unscheduled stops before its next stop (or) a few unscheduled drops in speed due to amber aspects, then while starting from the unscheduled stop or while crossing the signal, it shall move at a speed that will ensure it reaches its next stop on-time. However, the train’s speed shall never exceed MPS or the speed associated with the aspect of any signals it just crossed.
17. Note that the point above refers to trains with scheduled stops on the section. For trains that do not stop anywhere on the section, the rules in the point above read as follows:
    1. A train will move through the section only at a speed that will ensure it exits the section at the scheduled time. This means if a train has its route clear through the section, it will not try to move fast & reach early.
    2. If a train enters the section on-time, but had an unscheduled stop on the section (or) it had to drop speed due to amber aspects along the way, it will still aim to exit the section on-time. This means that it will move at a higher speed through the section than it would have if it did not have an unscheduled stop or didn't have to drop speed. However, the train’s speed shall never exceed MPS nor will it exceed the speed associated with the aspect of the signal it just crossed.
    3. If a train enters the section late, it will still aim to exit the section on-time. This means that it will move at a higher speed through the section than it would have if it had not entered the section late. However, the train’s speed shall never exceed MPS or the speeds associated with the aspect of each signal it crosses. This also applies if the train enters the section late & had unscheduled stops on the section.
18. When a train has an unscheduled stop at a station, it can stop on any track in the station.
19. When a train has a scheduled stop at a station, it must stop only on tracks with platforms. Stopping on a non-platform track will reduce the user’s score by 10 points. This is to ensure passengers aren’t inconvenienced.
20. When one of these stoppages is the final destination for the train, then the game engine must ensure that the train remains on the platform for 5min, after which the game engine can remove the train & free the platform.
21. A train can depart from the scheduled stop only at the scheduled departure time. Thus, if a train is early, it should wait until the scheduled departure time to depart. This is because passengers plan their arrival at the station based on the scheduled departure time.
22. A train must stop for the duration of the scheduled stop. The “duration” is defined as the time difference between the scheduled departure & arrival times for the train at that station. This has two scenarios:
    1. If a train arrives late, but before the scheduled departure, it must stay for the duration even if that means it will stay beyond the scheduled departure time. This is to avoid inconvenience to passengers in situations where a train arrives 1 minute before its scheduled departure time.
    2. If a train arrives beyond its scheduled departure time, then it must wait at the station for the scheduled duration.
23. Thus, from all the above scenarios, it’s hopefully clear that a late train can cover up its lag only in the area of the section in between scheduled stops. The more a train lags, the more it will find it difficult to cover up the lag, especially in the face of trains going in opposite directions or having more stops. Efficient handling of conflicting trains in these areas is the only way to ensure a good score.

## Administration area
In the administration area, the user can do administrative tasks. These are:

1. The user can add new trains,
    1. This means both passenger and goods trains. So there should be a provision, like a checkbox, for saying whether the train is a passenger or goods train. If a passenger train, get the stoppages. If not, just get the origin and destination and get the timings at the starting and end stations of the section.
2. The user can delete existing trains,
3. The user can add stoppages to trains,
4. The user can delete stoppages from trains,
5. The user can change the time a train arrives at a station,
6. The user can change the time a train leaves a station,
7. The user can change the MPS of the section,
8. The user can add new tracks
    1. to a station,
    2. as a new route
        1. The user can create the new route by holding the mouse down and dragging the mouse to create the new route.
        2. This is very complex; let us not have this in the first version.
9. The user can remove tracks from a station,
10. The user can remove a route entirely,
11. The user can add a platform to a track without one,
12. The user can remove the platform for a track, thus making it platform-less,
13. The user can add points to the tracks at a station.
14. The user can remove points to the tracks at a station,
15. The user can add signal posts to the tracks at a station,
    1. Because this is a single line section, all signals can be found only at stations, not in between them.
16. The user can remove signal posts from the tracks at a station,
    1. This is not safe. How about a warning message here?
17. The user can add a station,
18. By corollary, the user can delete an entire station,
    1. The information about this stopping is removed for all trains.

# Ease of installation
The game should not demand that the user install a database to save train & section related information. The game should also not demand that the user install advanced graphics tools/libraries. It is preferable if the game can bundle all required libraries along with the download.

However, the size of the download should not be too big. This is to avoid bundling a database or a JRE along with the download. The user should see only a small download, and should be able to start playing the game.
