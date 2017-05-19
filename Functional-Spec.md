# Introduction
The game is called Section Controller.

In railway parlance, a _section_ is that part of a railway route that exists between any two stations. The two stations may be consecutive or they may have multiple stations in between them. A railway route is said to be made up of one or many sections.

A _Section Controller_ is one who controls a section. The Section Controller (herein referred to as _SC_ ensures that no trains collide with each other. The SC does this by ensuring that there is sufficient “gap” between two trains, and that the paths taken by trains do not end in collisions. The SC also decides which train should go on which track, which train should go first, whether a late train can overtake an on-time train, etc. The SC also ensures on-time running of trains.

Actually, these decisions are made in collaboration with various railway men, such as the station master, the points man, the loco drivers, the guard, etc. Thus, this game should ideally be a multi-player game. However, initially, the game shall be designed as a single-player game, wherein the SC shall play the various roles. Here, the SC himself shall set the points, change the signals, etc. The game shall later on be made as a multi-player game. Hence for the purposes of this document, only the single-player game is considered now.

# Objectives
The objectives of this game are:
1. To provide a training platform for section controllers,
2. To provide scenario analysis for section controllers, so that they can analyse the impact of new trains on their section, and if required, recommend changes in timings, stoppages, etc.,
3. Point 2 holds for rail enthusiasts too, and
4. To analyse past ‘mistakes’ if necessary. That is, if a section controller handled a train in a particular situation in a particular manner, but later on realizes/feels that it could have been handled in a different manner so that the trains are on time, then he can use this game for verifying his intuition.

# Scores
All players need to have a username, so that scores can be matched against players.

_Scores?_ Oh yes, scores. The user shall be given 100 points when he first creates his username. The score will decrease/increase depending upon whether the train arrives late/early.

## When does the score decrease?
The following actions decrease his score.

### Train with its destination outside the section
1. A train has its origin on the section. It leaves the origin early/on-time but leaves the section late.
2. Having entered the section early/on-time, a train leaves the section late.
3. Having entered the section late, a train is further delayed in the section and leaves the section much later than it should have.

### Train with its destination in the section
1. A train has its origin and destination on the section. It leaves the origin station early/on-time but reaches its destination station late.
2. Having entered the section early/on-time, a train reaches its destination late.
3. Having entered the section late, a train is further delayed in the section and reaches its destination much later than it should have.
> Note that the user is not penalized for the train entering the section late. The user is only penalized for making the train more late. This also means that if the train leaves the section with the same time lag as it had when entering the section, then the user is not penalized at all. In such a case, the train is considered ‘on-time’.

## When does the score increase?
The following actions increase his score.

### Train with its destination outside the section
1. A train has its origin on the section. It leaves the origin on-time/late but leaves the section early/on-time.
2. Having entered the section late, a train leaves the section early/on-time.
3. Having entered the section early/on-time, a train is able to further decrease its time lag in the section and leaves the section much earlier than it should have.

### Train with its destination in the section
1. A train has its origin and destination on the section. It leaves the origin station on-time/late and reaches its destination station early/on-time.
2. Having entered the section late, a train reaches its destination early/on-time.
3. Having entered the section late, a train gains time in the section and reaches its destination much earlier than it would have.

The points decreased/increased are proportionate to the number of minutes the train was made late/early. For every minute that the train was made late, 10 points are to be deducted. For every minute that the train was made early, 10 points are to be added.
