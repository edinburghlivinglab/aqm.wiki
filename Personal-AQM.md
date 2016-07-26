## Design Decisions

By 'ego-centric', I mean a data visualisation approach which specifically adapts to the perspective of the user. An analogy would be something like a GPS navigation app as opposed to a conventional map display. The navigation app is centred on the location of the user, and tries to frame information in terms of the user's perspective, motion and direction. We could also think more broadly of an ego-centric information system as one which makes it easy for the information to be customised to the user's priorities and needs, through some combination of direct input by the user and by learning from past behaviour.

Examples of *in situ* displays: [Air Bare](http://brokensidewalk.com/2015/air-bare/).

* Reasons for choosing between an ego-centric vs non ego-centric information display
* Reasons for optimising for a specific display modality:
    - desktop
    - mobile device / wearable (e.g., [Air Transformed](http://betterwithdata.co/2015/air-transformed/))
    - semi-permanent *in situ* display 
    - transitory *in situ* display

## User Needs

Assuming that the visualisation is used as a 'decision-support' aid by individuals, it's useful to think about the kind of questions that the user might ask. For example:

* What is my current exposure?
* How does current exposure information effect my decisions (e.g. where to go)
* How does exposure here compare to nearby?
* How does exposure here now compare to yesterday, last week,... , predictions for later?
* What is my cumulative exposure today? [figuring out what cumulative exposure means could be tricky/infeasible]
* What is my cumulative exposure since X days ago?
* I'm experiencing difficult breathing right now:
    - does this give me evidence about what gases are most harmful to me?
    - what spikes in pollutants are occurring now?
    - what else might be relevant? (Wind speed and direction, other weather conditions, altitude, traffic congestion nearby, being indoors/outdoors, time of day, exertion)
    - what spikes in pollutants happened in the last few days (i.e., delayed reaction)?
    - is there a regular pattern in the relation between pollution spikes and my asthma attacks?