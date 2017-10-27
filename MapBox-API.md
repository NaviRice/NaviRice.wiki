## Documentation
```
https://www.mapbox.com/api-documentation/#introduction
```
## Get direction & steps
Direction API:
```
https://api.mapbox.com/directions/v5/mapbox/cycling/-71.80,42.27;-71.79,42.26?steps=true&access_token=
```
Sample response:
```javascript
{
   "waypoints":[
      {
         "name":"",
         "location":[
            -71.799999,
            42.27
         ]
      },
      {
         "name":"Franklin Street",
         "location":[
            -71.789994,
            42.260352
         ]
      }
   ],
   "routes":[
      {
         "legs":[
            {
               "steps":[
                  {
                     "intersections":[
                        {
                           "out":0,
                           "entry":[
                              true
                           ],
                           "location":[
                              -71.799999,
                              42.27
                           ],
                           "bearings":[
                              195
                           ]
                        }
                     ],
                     "geometry":"oz~`G~lfuLh@Lr@LnBb@",
                     "duration":37.3,
                     "distance":117.7,
                     "name":"",
                     "weight":49.4,
                     "mode":"cycling",
                     "maneuver":{
                        "bearing_after":195,
                        "bearing_before":0,
                        "type":"depart",
                        "location":[
                           -71.799999,
                           42.27
                        ],
                        "instruction":"Head south"
                     }
                  },
                  {
                     "intersections":[
                        {
                           "out":1,
                           "in":0,
                           "entry":[
                              false,
                              true,
                              true
                           ],
                           "location":[
                              -71.800318,
                              42.268969
                           ],
                           "bearings":[
                              15,
                              105,
                              195
                           ]
                        },
                        {
                           "out":1,
                           "in":3,
                           "entry":[
                              true,
                              true,
                              true,
                              false
                           ],
                           "location":[
                              -71.800268,
                              42.268963
                           ],
                           "bearings":[
                              15,
                              105,
                              195,
                              285
                           ]
                        },
                        {
                           "out":2,
                           "in":3,
                           "entry":[
                              true,
                              true,
                              true,
                              false
                           ],
                           "location":[
                              -71.799128,
                              42.268817
                           ],
                           "bearings":[
                              15,
                              75,
                              90,
                              285
                           ]
                        }
                     ],
                     "geometry":"at~`G~nfuL@ITeDD}@HcB",
                     "duration":38.5,
                     "distance":140.8,
                     "name":"School Street",
                     "weight":49.9,
                     "mode":"cycling",
                     "maneuver":{
                        "bearing_after":98,
                        "location":[
                           -71.800318,
                           42.268969
                        ],
                        "type":"turn",
                        "bearing_before":192,
                        "modifier":"left",
                        "instruction":"Turn left onto School Street"
                     }
                  },
                  {
                     "intersections":[
                        {
                           "out":1,
                           "in":2,
                           "entry":[
                              true,
                              true,
                              false,
                              true
                           ],
                           "location":[
                              -71.798628,
                              42.268774
                           ],
                           "bearings":[
                              90,
                              165,
                              270,
                              345
                           ]
                        }
                     ],
                     "geometry":"yr~`GldfuLlDg@PC",
                     "duration":32.3,
                     "distance":109.2,
                     "name":"Major Taylor Boulevard",
                     "weight":43.5,
                     "mode":"cycling",
                     "maneuver":{
                        "bearing_after":170,
                        "location":[
                           -71.798628,
                           42.268774
                        ],
                        "type":"turn",
                        "bearing_before":95,
                        "modifier":"right",
                        "instruction":"Turn right onto Major Taylor Boulevard"
                     }
                  },
                  {
                     "intersections":[
                        {
                           "out":0,
                           "in":3,
                           "entry":[
                              true,
                              true,
                              true,
                              false
                           ],
                           "location":[
                              -71.798413,
                              42.267805
                           ],
                           "bearings":[
                              90,
                              165,
                              270,
                              345
                           ]
                        },
                        {
                           "out":0,
                           "in":2,
                           "entry":[
                              true,
                              true,
                              false,
                              true
                           ],
                           "location":[
                              -71.798255,
                              42.267797
                           ],
                           "bearings":[
                              90,
                              165,
                              270,
                              345
                           ]
                        }
                     ],
                     "geometry":"yl~`G`cfuL@]FgE@K?[@gB@u@@UBQHs@",
                     "duration":55,
                     "distance":215.7,
                     "name":"Thomas Street",
                     "weight":68.2,
                     "mode":"cycling",
                     "maneuver":{
                        "bearing_after":92,
                        "location":[
                           -71.798413,
                           42.267805
                        ],
                        "type":"turn",
                        "bearing_before":170,
                        "modifier":"left",
                        "instruction":"Turn left onto Thomas Street"
                     }
                  },
                  {
                     "intersections":[
                        {
                           "out":2,
                           "in":3,
                           "entry":[
                              true,
                              true,
                              true,
                              false,
                              true
                           ],
                           "location":[
                              -71.795808,
                              42.267652
                           ],
                           "bearings":[
                              105,
                              165,
                              180,
                              285,
                              345
                           ]
                        },
                        {
                           "out":1,
                           "in":3,
                           "entry":[
                              true,
                              true,
                              true,
                              false
                           ],
                           "location":[
                              -71.795687,
                              42.266606
                           ],
                           "bearings":[
                              90,
                              180,
                              270,
                              345
                           ]
                        },
                        {
                           "out":2,
                           "in":0,
                           "entry":[
                              false,
                              true,
                              true,
                              true
                           ],
                           "location":[
                              -71.795664,
                              42.266451
                           ],
                           "bearings":[
                              0,
                              90,
                              165,
                              270
                           ]
                        },
                        {
                           "out":1,
                           "in":2,
                           "entry":[
                              true,
                              true,
                              false
                           ],
                           "location":[
                              -71.795258,
                              42.264848
                           ],
                           "bearings":[
                              0,
                              165,
                              330
                           ]
                        },
                        {
                           "out":1,
                           "in":2,
                           "entry":[
                              true,
                              true,
                              false
                           ],
                           "location":[
                              -71.795017,
                              42.263735
                           ],
                           "bearings":[
                              90,
                              165,
                              345
                           ]
                        },
                        {
                           "out":0,
                           "in":2,
                           "entry":[
                              true,
                              true,
                              false
                           ],
                           "location":[
                              -71.794978,
                              42.263518
                           ],
                           "bearings":[
                              165,
                              255,
                              345
                           ]
                        }
                     ],
                     "geometry":"yk~`GxreuLV@L@z@GlBS^EvBS|@Kb@Gr@M\\KRMbBUbBUTCj@GbBUTCZGNE",
                     "duration":136.49999999999997,
                     "distance":559.6,
                     "name":"Summer Street",
                     "weight":181.20000000000005,
                     "mode":"cycling",
                     "maneuver":{
                        "bearing_after":184,
                        "location":[
                           -71.795808,
                           42.267652
                        ],
                        "type":"turn",
                        "bearing_before":104,
                        "modifier":"right",
                        "instruction":"Turn right onto Summer Street"
                     }
                  },
                  {
                     "intersections":[
                        {
                           "out":1,
                           "in":2,
                           "entry":[
                              true,
                              true,
                              false
                           ],
                           "location":[
                              -71.794784,
                              42.262693
                           ],
                           "bearings":[
                              150,
                              165,
                              345
                           ]
                        }
                     ],
                     "geometry":"yl}`GjleuLz@ML?d@H",
                     "duration":15.6,
                     "distance":63.4,
                     "name":"Summer Street",
                     "weight":20.6,
                     "mode":"cycling",
                     "maneuver":{
                        "bearing_after":168,
                        "location":[
                           -71.794784,
                           42.262693
                        ],
                        "type":"continue",
                        "bearing_before":167,
                        "modifier":"straight",
                        "instruction":"Continue straight to stay on Summer Street"
                     }
                  },
                  {
                     "intersections":[
                        {
                           "out":2,
                           "in":0,
                           "entry":[
                              false,
                              false,
                              true
                           ],
                           "location":[
                              -71.794762,
                              42.262131
                           ],
                           "bearings":[
                              15,
                              45,
                              210
                           ]
                        },
                        {
                           "out":1,
                           "in":0,
                           "entry":[
                              false,
                              true,
                              true
                           ],
                           "location":[
                              -71.794814,
                              42.262059
                           ],
                           "bearings":[
                              30,
                              195,
                              225
                           ]
                        },
                        {
                           "out":0,
                           "in":2,
                           "entry":[
                              true,
                              true,
                              false
                           ],
                           "location":[
                              -71.794679,
                              42.261796
                           ],
                           "bearings":[
                              120,
                              270,
                              300
                           ]
                        },
                        {
                           "out":1,
                           "in":2,
                           "entry":[
                              true,
                              true,
                              false
                           ],
                           "location":[
                              -71.794598,
                              42.261771
                           ],
                           "bearings":[
                              105,
                              135,
                              285
                           ]
                        },
                        {
                           "out":0,
                           "in":1,
                           "entry":[
                              true,
                              false,
                              true
                           ],
                           "location":[
                              -71.794077,
                              42.261324
                           ],
                           "bearings":[
                              165,
                              330,
                              345
                           ]
                        }
                     ],
                     "geometry":"ii}`GfleuL@@DDD@B@F@HALEFGBC@C@EBG@GNUHMT[PQVULIn@WVIZIf@Gr@C",
                     "duration":68.2,
                     "distance":235.29999999999998,
                     "name":"Grafton Street",
                     "weight":92.6,
                     "mode":"cycling",
                     "maneuver":{
                        "exit":3,
                        "bearing_after":213,
                        "location":[
                           -71.794762,
                           42.262131
                        ],
                        "type":"roundabout",
                        "bearing_before":189,
                        "modifier":"slight right",
                        "instruction":"Enter the roundabout and take the 3rd exit onto Grafton Street"
                     }
                  },
                  {
                     "intersections":[
                        {
                           "out":1,
                           "in":0,
                           "entry":[
                              false,
                              true,
                              true,
                              true
                           ],
                           "location":[
                              -71.793745,
                              42.260288
                           ],
                           "bearings":[
                              0,
                              75,
                              180,
                              255
                           ]
                        },
                        {
                           "out":0,
                           "in":2,
                           "entry":[
                              true,
                              true,
                              false
                           ],
                           "location":[
                              -71.792347,
                              42.260364
                           ],
                           "bearings":[
                              90,
                              180,
                              270
                           ]
                        },
                        {
                           "out":0,
                           "in":2,
                           "entry":[
                              true,
                              true,
                              false
                           ],
                           "location":[
                              -71.791058,
                              42.260363
                           ],
                           "bearings":[
                              90,
                              180,
                              270
                           ]
                        }
                     ],
                     "geometry":"y}|`G|eeuLEYCYC_@?Y?iD?aG?}C@w@",
                     "duration":74.4,
                     "distance":309.8,
                     "name":"Franklin Street",
                     "weight":99,
                     "mode":"cycling",
                     "maneuver":{
                        "bearing_after":71,
                        "location":[
                           -71.793745,
                           42.260288
                        ],
                        "type":"turn",
                        "bearing_before":175,
                        "modifier":"left",
                        "instruction":"Turn left onto Franklin Street"
                     }
                  },
                  {
                     "intersections":[
                        {
                           "in":0,
                           "entry":[
                              true
                           ],
                           "location":[
                              -71.789994,
                              42.260352
                           ],
                           "bearings":[
                              271
                           ]
                        }
                     ],
                     "geometry":"e~|`GlnduL",
                     "duration":0,
                     "distance":0,
                     "name":"Franklin Street",
                     "weight":0,
                     "mode":"cycling",
                     "maneuver":{
                        "bearing_after":0,
                        "location":[
                           -71.789994,
                           42.260352
                        ],
                        "type":"arrive",
                        "bearing_before":91,
                        "modifier":"right",
                        "instruction":"You have arrived at your destination, on the right"
                     }
                  }
               ],
               "weight":604.4,
               "distance":1751.4,
               "summary":"Summer Street, Franklin Street",
               "duration":457.8
            }
         ],
         "weight_name":"cyclability",
         "geometry":"oz~`G~lfuLlE~@f@qI~Dk@NkLN{Ad@B~JaAhCo@jNmBvAT|BsCpBu@zAKMsA@{S",
         "weight":604.4,
         "distance":1751.4,
         "duration":457.8
      }
   ],
   "code":"Ok",
   "uuid":"cj9abqntt003l5onitwitpfru"
}
```
## Direction icons
```
https://github.com/mapbox/directions-icons
```
## Extract instruction & direction icon from map data
```javascript
/**
 * Get fake steps between source and destination
 *
 * @returns Array of steps
 */
function getSteps() {
    const stepsData = getStepsData();
    return stepsData
        .map(step => step['maneuver'])
        .map(maneuver => ({
            icon: maneuver.modifier ? `${maneuver.type}_${maneuver.modifier.split(' ').join('_')}` : `${maneuver.type}`,
            description: maneuver.instruction
        }));
}


function getStepsData() {
    return [{
        "intersections": [{
            "out": 0,
            "entry": [true],
            "location": [-71.799999, 42.27],
            "bearings": [195]
        }],
        "geometry": {
            "coordinates": [[-71.799999, 42.27], [-71.800072, 42.269793], [-71.800143, 42.269527], [-71.800318, 42.268969]],
            "type": "LineString"
        },
        "duration": 37.3,
        "distance": 117.7,
        "name": "",
        "weight": 49.4,
        "mode": "cycling",
        "maneuver": {
            "bearing_after": 195,
            "bearing_before": 0,
            "type": "depart",
            "location": [-71.799999, 42.27],
            "instruction": "Head south"
        }
    }, {
        "intersections": [{
            "out": 1,
            "in": 0,
            "entry": [false, true, true],
            "location": [-71.800318, 42.268969],
            "bearings": [15, 105, 195]
        }, {
            "out": 1,
            "in": 3,
            "entry": [true, true, true, false],
            "location": [-71.800268, 42.268963],
            "bearings": [15, 105, 195, 285]
        }, {
            "out": 2,
            "in": 3,
            "entry": [true, true, true, false],
            "location": [-71.799128, 42.268817],
            "bearings": [15, 75, 90, 285]
        }],
        "geometry": {
            "coordinates": [[-71.800318, 42.268969], [-71.800268, 42.268963], [-71.79944, 42.26885], [-71.799128, 42.268817], [-71.798628, 42.268774]],
            "type": "LineString"
        },
        "duration": 38.5,
        "distance": 140.8,
        "name": "School Street",
        "weight": 49.9,
        "mode": "cycling",
        "maneuver": {
            "bearing_after": 98,
            "location": [-71.800318, 42.268969],
            "type": "turn",
            "bearing_before": 192,
            "modifier": "left",
            "instruction": "Turn left onto School Street"
        }
    }, {
        "intersections": [{
            "out": 1,
            "in": 2,
            "entry": [true, true, false, true],
            "location": [-71.798628, 42.268774],
            "bearings": [90, 165, 270, 345]
        }],
        "geometry": {
            "coordinates": [[-71.798628, 42.268774], [-71.798432, 42.267902], [-71.798413, 42.267805]],
            "type": "LineString"
        },
        "duration": 32.3,
        "distance": 109.2,
        "name": "Major Taylor Boulevard",
        "weight": 43.5,
        "mode": "cycling",
        "maneuver": {
            "bearing_after": 170,
            "location": [-71.798628, 42.268774],
            "type": "turn",
            "bearing_before": 95,
            "modifier": "right",
            "instruction": "Turn right onto Major Taylor Boulevard"
        }
    }, {
        "intersections": [{
            "out": 0,
            "in": 3,
            "entry": [true, true, true, false],
            "location": [-71.798413, 42.267805],
            "bearings": [90, 165, 270, 345]
        }, {
            "out": 0,
            "in": 2,
            "entry": [true, true, false, true],
            "location": [-71.798255, 42.267797],
            "bearings": [90, 165, 270, 345]
        }],
        "geometry": {
            "coordinates": [[-71.798413, 42.267805], [-71.798255, 42.267797], [-71.797264, 42.267757], [-71.797202, 42.267754], [-71.797064, 42.26775], [-71.796536, 42.267742], [-71.79627, 42.267729], [-71.796164, 42.267721], [-71.796065, 42.267704], [-71.795808, 42.267652]],
            "type": "LineString"
        },
        "duration": 55,
        "distance": 215.7,
        "name": "Thomas Street",
        "weight": 68.2,
        "mode": "cycling",
        "maneuver": {
            "bearing_after": 92,
            "location": [-71.798413, 42.267805],
            "type": "turn",
            "bearing_before": 170,
            "modifier": "left",
            "instruction": "Turn left onto Thomas Street"
        }
    }, {
        "intersections": [{
            "out": 2,
            "in": 3,
            "entry": [true, true, true, false, true],
            "location": [-71.795808, 42.267652],
            "bearings": [105, 165, 180, 285, 345]
        }, {
            "out": 1,
            "in": 3,
            "entry": [true, true, true, false],
            "location": [-71.795687, 42.266606],
            "bearings": [90, 180, 270, 345]
        }, {
            "out": 2,
            "in": 0,
            "entry": [false, true, true, true],
            "location": [-71.795664, 42.266451],
            "bearings": [0, 90, 165, 270]
        }, {
            "out": 1,
            "in": 2,
            "entry": [true, true, false],
            "location": [-71.795258, 42.264848],
            "bearings": [0, 165, 330]
        }, {
            "out": 1,
            "in": 2,
            "entry": [true, true, false],
            "location": [-71.795017, 42.263735],
            "bearings": [90, 165, 345]
        }, {
            "out": 0,
            "in": 2,
            "entry": [true, true, false],
            "location": [-71.794978, 42.263518],
            "bearings": [165, 255, 345]
        }],
        "geometry": {
            "coordinates": [[-71.795808, 42.267652], [-71.795824, 42.267527], [-71.795834, 42.267457], [-71.795791, 42.267159], [-71.795687, 42.266606], [-71.795664, 42.266451], [-71.795556, 42.265849], [-71.795502, 42.26554], [-71.795459, 42.265357], [-71.795386, 42.265095], [-71.795325, 42.264952], [-71.795258, 42.264848], [-71.795146, 42.264346], [-71.795042, 42.263853], [-71.795017, 42.263735], [-71.794978, 42.263518], [-71.794872, 42.263018], [-71.794846, 42.262912], [-71.794806, 42.262772], [-71.794784, 42.262693]],
            "type": "LineString"
        },
        "duration": 136.49999999999997,
        "distance": 559.6,
        "name": "Summer Street",
        "weight": 181.20000000000005,
        "mode": "cycling",
        "maneuver": {
            "bearing_after": 184,
            "location": [-71.795808, 42.267652],
            "type": "turn",
            "bearing_before": 104,
            "modifier": "right",
            "instruction": "Turn right onto Summer Street"
        }
    }, {
        "intersections": [{
            "out": 1,
            "in": 2,
            "entry": [true, true, false],
            "location": [-71.794784, 42.262693],
            "bearings": [150, 165, 345]
        }],
        "geometry": {
            "coordinates": [[-71.794784, 42.262693], [-71.794712, 42.262392], [-71.794714, 42.262315], [-71.794762, 42.262131]],
            "type": "LineString"
        },
        "duration": 15.6,
        "distance": 63.4,
        "name": "Summer Street",
        "weight": 20.6,
        "mode": "cycling",
        "maneuver": {
            "bearing_after": 168,
            "location": [-71.794784, 42.262693],
            "type": "continue",
            "bearing_before": 167,
            "modifier": "straight",
            "instruction": "Continue straight to stay on Summer Street"
        }
    }, {
        "intersections": [{
            "out": 2,
            "in": 0,
            "entry": [false, false, true],
            "location": [-71.794762, 42.262131],
            "bearings": [15, 45, 210]
        }, {
            "out": 1,
            "in": 0,
            "entry": [false, true, true],
            "location": [-71.794814, 42.262059],
            "bearings": [30, 195, 225]
        }, {
            "out": 0,
            "in": 2,
            "entry": [true, true, false],
            "location": [-71.794679, 42.261796],
            "bearings": [120, 270, 300]
        }, {
            "out": 1,
            "in": 2,
            "entry": [true, true, false],
            "location": [-71.794598, 42.261771],
            "bearings": [105, 135, 285]
        }, {
            "out": 0,
            "in": 1,
            "entry": [true, false, true],
            "location": [-71.794077, 42.261324],
            "bearings": [165, 330, 345]
        }],
        "geometry": {
            "coordinates": [[-71.794762, 42.262131], [-71.794773, 42.262121], [-71.794798, 42.262089], [-71.794814, 42.262059], [-71.79482, 42.262043], [-71.794828, 42.262002], [-71.794824, 42.261952], [-71.794789, 42.261879], [-71.79475, 42.26184], [-71.794727, 42.261823], [-71.794706, 42.26181], [-71.794679, 42.261796], [-71.794641, 42.261782], [-71.794598, 42.261771], [-71.794492, 42.26169], [-71.794424, 42.26164], [-71.794282, 42.261528], [-71.794187, 42.261439], [-71.794077, 42.261324], [-71.794029, 42.261245], [-71.793906, 42.261006], [-71.79386, 42.260893], [-71.793809, 42.260746], [-71.793766, 42.26055], [-71.793745, 42.260288]],
            "type": "LineString"
        },
        "duration": 68.2,
        "distance": 235.29999999999998,
        "name": "Grafton Street",
        "weight": 92.6,
        "mode": "cycling",
        "maneuver": {
            "exit": 3,
            "bearing_after": 213,
            "location": [-71.794762, 42.262131],
            "type": "roundabout",
            "bearing_before": 189,
            "modifier": "slight right",
            "instruction": "Enter the roundabout and take the 3rd exit onto Grafton Street"
        }
    }, {
        "intersections": [{
            "out": 1,
            "in": 0,
            "entry": [false, true, true, true],
            "location": [-71.793745, 42.260288],
            "bearings": [0, 75, 180, 255]
        }, {
            "out": 0,
            "in": 2,
            "entry": [true, true, false],
            "location": [-71.792347, 42.260364],
            "bearings": [90, 180, 270]
        }, {
            "out": 0,
            "in": 2,
            "entry": [true, true, false],
            "location": [-71.791058, 42.260363],
            "bearings": [90, 180, 270]
        }],
        "geometry": {
            "coordinates": [[-71.793745, 42.260288], [-71.793622, 42.260318], [-71.793488, 42.26034], [-71.79333, 42.26036], [-71.7932, 42.260362], [-71.792347, 42.260364], [-71.791058, 42.260363], [-71.790271, 42.260355], [-71.789994, 42.260352]],
            "type": "LineString"
        },
        "duration": 74.4,
        "distance": 309.8,
        "name": "Franklin Street",
        "weight": 99,
        "mode": "cycling",
        "maneuver": {
            "bearing_after": 71,
            "location": [-71.793745, 42.260288],
            "type": "turn",
            "bearing_before": 175,
            "modifier": "left",
            "instruction": "Turn left onto Franklin Street"
        }
    }, {
        "intersections": [{
            "in": 0,
            "entry": [true],
            "location": [-71.789994, 42.260352],
            "bearings": [271]
        }],
        "geometry": {
            "coordinates": [[-71.789994, 42.260352], [-71.789994, 42.260352]],
            "type": "LineString"
        },
        "duration": 0,
        "distance": 0,
        "name": "Franklin Street",
        "weight": 0,
        "mode": "cycling",
        "maneuver": {
            "bearing_after": 0,
            "location": [-71.789994, 42.260352],
            "type": "arrive",
            "bearing_before": 91,
            "modifier": "right",
            "instruction": "You have arrived at your destination, on the right"
        }
    }];
}
```
Preview:

![](https://preview.ibb.co/dCdT86/Screen_Shot_2017_10_27_at_4_23_27_PM.png)
```javascript
window.onload = () => {

    let steps = getSteps();

    let stepsEl = document.querySelector('#steps');
    let template = Handlebars.compile(`
    {{#each steps}}
        <li>
            <img src="icons/{{icon}}.svg">
            {{{description}}}
        </li>
    {{/each}}
    `);
    stepsEl.innerHTML = template({
        steps: steps
    });
};
```
## Sprite
Collection of symbols and street signs
![](https://www.mapbox.com/help/img/screenshots/sprite.png)
```
https://www.mapbox.com/help/define-sprite
```
## Map GL for rendering 3D buildings
Need to reverse engineer this javascript library to get tile data
![](https://preview.ibb.co/jRNGvm/Screen_Shot_2017_10_27_at_4_34_14_PM.png)
```
https://github.com/mapbox/mapbox-gl-js
```
