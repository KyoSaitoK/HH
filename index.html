import json, re, os

KET_LISTENING_TESTS = [
    {
        "id": "ket5_t1",
        "book": "KET 5",
        "test": "Test 1",
        "title": "KET 5 – Test 1 (Mun English)",
        "videoId": "yfKDs7im3z8",
        "url": "https://www.youtube.com/watch?v=yfKDs7im3z8",
        "p1Start": 0,
        "p2Start": 267,
        "p2End": 442,
        "ansStart": 1097,
        "part1": [
            {
                "qNum": 1,
                "question": "How will Jill go to the football match?",
                "options": ["By car (driving)", "By bus", "On foot (walking)"],
                "correct": "On foot (walking)",
                "script": "I was going to [drive] but I think parking will be difficult... I'm going to walk if you want to come with me. — Okay then, that's cheaper than the bus."
            },
            {
                "qNum": 2,
                "question": "Who's going to visit the woman?",
                "options": ["Her nephew as a 10-year-old boy", "Her nephew (now a father, without the baby)", "Her nephew with his baby"],
                "correct": "Her nephew (now a father, without the baby)",
                "script": "My sister's son is coming to stay with me tomorrow... Well he's a father now you know, but he's not bringing the baby with him."
            },
            {
                "qNum": 3,
                "question": "What will Ruby do tonight?",
                "options": ["Go to the cinema", "Do her schoolwork", "Clean her shoes"],
                "correct": "Go to the cinema",
                "script": "Kate's just phoned, she wants me to go to the cinema this evening. — You can't go out if you haven't finished your schoolwork. — But I have, and I've even cleaned my shoes. — That's all right then."
            },
            {
                "qNum": 4,
                "question": "How much did the woman's desk cost?",
                "options": ["£55.00", "£60.50", "£66.50"],
                "correct": "£66.50",
                "script": "I've just spent £60.50 on a new desk. — Well I paid £66.50 for mine. I saw one for £55 but it wasn't very good."
            },
            {
                "qNum": 5,
                "question": "Where's the man's watch?",
                "options": ["In the kitchen", "On the bath", "On the bed"],
                "correct": "On the bath",
                "script": "I've looked in the kitchen and it's not there. — Here it is, you left it on the bath before you went to bed."
            }
        ],
        "part2": {
            "instruction": "Listen to Lena talking to a friend about some restaurants. What is the problem with each one?",
            "leftLabel": "Restaurant",
            "rightLabel": "Problem",
            "example": {"item": "Rose Garden", "match": "Too cold (tables outside)"},
            "options": [
                "Too cold (tables outside)",
                "Not big enough (too small)",
                "Too dark (lights too low)",
                "Fully booked (no free tables)",
                "Music too loud",
                "Too expensive",
                "Still closed",
                "Food is bad"
            ],
            "items": [
                {"qNum": 6, "item": "Carla's Café", "correct": "Not big enough (too small)", "script": "It's open again now, but it's not big enough for all of our class."},
                {"qNum": 7, "item": "Pizza Place", "correct": "Too dark (lights too low)", "script": "The food's good, but they turn the lights so low it's impossible to read the menu."},
                {"qNum": 8, "item": "Curry House", "correct": "Fully booked (no free tables)", "script": "I phoned them yesterday, they're fully booked on Saturday so there won't be any tables free."},
                {"qNum": 9, "item": "Captain Crab", "correct": "Music too loud", "script": "The music was so loud it was impossible to have a conversation."},
                {"qNum": 10, "item": "Carlton Hotel", "correct": "Too expensive", "script": "Even a snack there costs a lot of money, we need a cheaper restaurant."}
            ]
        }
    },
    {
        "id": "ket5_t2",
        "book": "KET 5",
        "test": "Test 2",
        "title": "KET 5 – Test 2 (Mun English)",
        "videoId": "gawMhs1nYb0",
        "url": "https://www.youtube.com/watch?v=gawMhs1nYb0",
        "p1Start": 0,
        "p2Start": 276,
        "p2End": 465,
        "ansStart": 1084,
        "part1": [
            {
                "qNum": 1,
                "question": "Where will the man and woman meet?",
                "options": ["Outside the cinema", "At the station", "At the café"],
                "correct": "Outside the cinema",
                "script": "I'll see you outside the cinema at 6:00... we need to be at the cinema at 6:00 to buy the tickets, then we can go to the café."
            },
            {
                "qNum": 2,
                "question": "What's the date of Emma's birthday party?",
                "options": ["20th June", "20th July", "21st July"],
                "correct": "21st July",
                "script": "Emma's 20th birthday party in June? — It's in July actually. — Oh yes of course, the 21st isn't it? — That's right."
            },
            {
                "qNum": 3,
                "question": "Where is Nora's watch?",
                "options": ["On the bookshelf", "On the kitchen table", "On her mother's wrist (she's wearing it)"],
                "correct": "On her mother's wrist (she's wearing it)",
                "script": "It's in the kitchen Nora, on the table. — That's your watch Mum. — Oh then I'm wearing yours! Sorry."
            },
            {
                "qNum": 4,
                "question": "How much is a ticket for tonight's match?",
                "options": ["£3.50", "£6.00", "£10.00"],
                "correct": "£3.50",
                "script": "Most weeks they're £6, but it's a special price tonight: £3.50."
            },
            {
                "qNum": 5,
                "question": "Which is the boy's brother?",
                "options": ["Dark hair, no glasses", "Blonde hair with glasses", "Dark hair with glasses"],
                "correct": "Blonde hair with glasses",
                "script": "My brother's got blonde hair. — Oh yes, and he's got the same glasses as you."
            }
        ],
        "part2": {
            "instruction": "Listen to Amy telling her father about her shopping trip. What did she and her friends buy?",
            "leftLabel": "Person",
            "rightLabel": "Thing bought",
            "example": {"item": "Amy", "match": "Video"},
            "options": ["Video", "Suitcase", "Magazine", "Sweater", "Picture / photo", "CD", "Mobile phone", "Shoes"],
            "items": [
                {"qNum": 6, "item": "Alison", "correct": "Suitcase", "script": "Alison wants to take all her shoes on holiday and her suitcase is too small. She bought a new one."},
                {"qNum": 7, "item": "Helen", "correct": "Magazine", "script": "She bought a magazine that had information about all the different kinds [of mobile phones]."},
                {"qNum": 8, "item": "Lucy", "correct": "Sweater", "script": "She looked at some beautiful shoes but they were too expensive. I think her mum will like the sweater she bought."},
                {"qNum": 9, "item": "Kerry / Carrie", "correct": "Picture / photo", "script": "What did Carrie buy? — A picture of our favourite band playing at a concert."},
                {"qNum": 10, "item": "Jo", "correct": "CD", "script": "Is that the band you saw with Jo? — Yes, she got their new CD today."}
            ]
        }
    },
    {
        "id": "ket5_t3",
        "book": "KET 5",
        "test": "Test 3",
        "title": "KET 5 – Test 3 (Mun English)",
        "videoId": "df8gqnutSRI",
        "url": "https://www.youtube.com/watch?v=df8gqnutSRI",
        "p1Start": 0,
        "p2Start": 307,
        "p2End": 487,
        "ansStart": 1094,
        "part1": [
            {
                "qNum": 1,
                "question": "Which boy is Peter?",
                "options": ["Standing on the left", "Standing in the middle", "Standing on the right"],
                "correct": "Standing in the middle",
                "script": "He's standing in the middle because the other two weren't speaking to each other that day."
            },
            {
                "qNum": 2,
                "question": "Which day will they go to the cinema?",
                "options": ["Tuesday", "Wednesday", "Thursday"],
                "correct": "Tuesday",
                "script": "I can't [on Thursday]... How about Tuesday or if not Wednesday? — Tuesday night is fine, I can't on Wednesday."
            },
            {
                "qNum": 3,
                "question": "What are they going to do on Saturday?",
                "options": ["Go to the beach", "Do history work", "Watch / play a football match"],
                "correct": "Go to the beach",
                "script": "There are no classes on Monday because of the football match. — Oh great, I'll go [to the beach] with you then."
            },
            {
                "qNum": 4,
                "question": "Where does Paul live?",
                "options": ["Number 31", "Number 32", "Number 33"],
                "correct": "Number 33",
                "script": "In the house that was for sale, number 32? — The one next to it, 33. Kevin is coming to live at number 31."
            },
            {
                "qNum": 5,
                "question": "Where are they going to put the computer?",
                "options": ["In the bedroom", "In the kitchen", "In the living room"],
                "correct": "In the living room",
                "script": "Kitchen gets very hot in there. — The living room is nicer. — Well it's noisy when the TV is on, but we can try it there."
            }
        ],
        "part2": {
            "instruction": "Listen to Janet talking to her friend about a party. What did each person wear?",
            "leftLabel": "Person",
            "rightLabel": "Clothes",
            "example": {"item": "Sue", "match": "Long skirt"},
            "options": ["Long skirt", "Sweater (gold flowers)", "Black jeans", "Blue Chinese dress", "Blouse (silver buttons)", "T-shirt", "Suit", "White jacket"],
            "items": [
                {"qNum": 6, "item": "Emma", "correct": "Sweater (gold flowers)", "script": "One of her presents was a sweater with gold flowers on the front and she wore that."},
                {"qNum": 7, "item": "Mike", "correct": "Black jeans", "script": "He was in jeans, but they were black and he looked great."},
                {"qNum": 8, "item": "Michelle", "correct": "Blue Chinese dress", "script": "She wanted to wear my white jacket but it was too small. She had on a blue Chinese dress."},
                {"qNum": 9, "item": "Rachel", "correct": "Blouse (silver buttons)", "script": "The blouse with the silver buttons, I've seen her in it before."},
                {"qNum": 10, "item": "Jason", "correct": "T-shirt", "script": "Jason came straight from work so he'd still got on that T-shirt he wears at the restaurant."}
            ]
        }
    },
    {
        "id": "ket5_t4",
        "book": "KET 5",
        "test": "Test 4",
        "title": "KET 5 – Test 4 (Mun English)",
        "videoId": "7nnlWZIWElM",
        "url": "https://www.youtube.com/watch?v=7nnlWZIWElM",
        "p1Start": 0,
        "p2Start": 311,
        "p2End": 493,
        "ansStart": 1082,
        "part1": [
            {
                "qNum": 1,
                "question": "What are the boys going to do?",
                "options": ["Go fishing", "Play football", "Play tennis"],
                "correct": "Play tennis",
                "script": "If we play [tennis] in the park we can go and get a drink in the café afterwards. — Well all right... and fishing is boring anyway."
            },
            {
                "qNum": 2,
                "question": "Which tent does the girl choose?",
                "options": ["Tall tent (stand up in)", "Round 3-person tent", "Small 2-person tent (lightest)"],
                "correct": "Small 2-person tent (lightest)",
                "script": "This one here is for two people so it's even lighter. — Oh that'll be best."
            },
            {
                "qNum": 3,
                "question": "Which one is Ruth's bike?",
                "options": ["Bag on the back & water bottle", "Bag on the back only (no bottle)", "Water bottle only (no bag)"],
                "correct": "Bag on the back & water bottle",
                "script": "You can use the bag on the back... yours has got a water bottle too hasn't it? — That's right."
            },
            {
                "qNum": 4,
                "question": "What does Sarah's dad do?",
                "options": ["Doctor", "Cook", "Ambulance driver"],
                "correct": "Ambulance driver",
                "script": "Only my mum is [a doctor]. My dad was a cook, but he works for the hospital now — he drives an ambulance."
            },
            {
                "qNum": 5,
                "question": "Which picture is the woman asking about?",
                "options": ["Oil painting of Swiss mountains", "Summer flowers (below mountains)", "Artist portrait in magazine"],
                "correct": "Summer flowers (below mountains)",
                "script": "The oil painting of the Swiss mountains? — That's beautiful, but I meant the one below it. — Oh, the summer flowers."
            }
        ],
        "part2": {
            "instruction": "Listen to Carrie talking to a friend about her new room. Where do they decide to put her things?",
            "leftLabel": "Item",
            "rightLabel": "Place",
            "example": {"item": "Computer", "match": "Desk"},
            "options": ["Desk", "Floor (near the desk)", "Big cupboard", "Table", "Sofa", "Shelf", "Bed", "Small cupboard"],
            "items": [
                {"qNum": 6, "item": "Books (dictionaries)", "correct": "Floor (near the desk)", "script": "They're dictionaries, leave them on the floor near the desk, I use them all the time."},
                {"qNum": 7, "item": "Plant", "correct": "Big cupboard", "script": "It should be by the window, can you put it on this big cupboard?"},
                {"qNum": 8, "item": "Lamp", "correct": "Table", "script": "Let's move this small cupboard and then it can go on the table like this."},
                {"qNum": 9, "item": "Pillow", "correct": "Sofa", "script": "It should be on the sofa, I don't want it on the bed."},
                {"qNum": 10, "item": "Old toy bear", "correct": "Shelf", "script": "It's always been on my bed. It can go on the shelf now."}
            ]
        }
    },
    {
        "id": "ket6_t1",
        "book": "KET 6",
        "test": "Test 1",
        "title": "KET 6 – Test 1 (Mun English)",
        "videoId": "tE5ihjLrh_U",
        "url": "https://www.youtube.com/watch?v=tE5ihjLrh_U",
        "p1Start": 0,
        "p2Start": 301,
        "p2End": 471,
        "ansStart": 1071,
        "part1": [
            {
                "qNum": 1,
                "question": "What must the man turn off?",
                "options": ["Lights upstairs", "Radio", "Television"],
                "correct": "Television",
                "script": "Wait a minute, I can hear the radio in the kitchen. — Oh dear, that's the television, I was watching the news. Can you go and turn it off?"
            },
            {
                "qNum": 2,
                "question": "Where's the girl's pen?",
                "options": ["In her bag", "On the kitchen table", "By the phone"],
                "correct": "By the phone",
                "script": "Oh I know, it's by the phone — I used it again to take a message."
            },
            {
                "qNum": 3,
                "question": "What will the boy do this evening?",
                "options": ["Practise the guitar", "Wash the car", "Watch a football match"],
                "correct": "Watch a football match",
                "script": "Sorry Mum, I'm going to go and watch Matthew play [football]. I'll do the car at the weekend."
            },
            {
                "qNum": 4,
                "question": "What animals did they see on their holiday?",
                "options": ["Monkeys", "Lions", "Elephants"],
                "correct": "Monkeys",
                "script": "Lots of them [monkeys], but we weren't so lucky with the lions... not this time [elephants]."
            },
            {
                "qNum": 5,
                "question": "What does the man want to buy?",
                "options": ["Jacket", "Shirt", "Sweater"],
                "correct": "Sweater",
                "script": "I've got lots of shirts already. I need something warm [a sweater] to wear under my jacket."
            }
        ],
        "part2": {
            "instruction": "Listen to David and Eva talking about a school art lesson. Where did they and their friends go to draw their pictures?",
            "leftLabel": "Person",
            "rightLabel": "Place",
            "example": {"item": "David", "match": "Museum"},
            "options": ["Museum", "Market", "Park", "Sports centre (pool)", "Bank", "Café", "Castle", "River"],
            "items": [
                {"qNum": 6, "item": "Eva", "correct": "Market", "script": "I couldn't decide between the castle and the market. In the end I did a drawing of people buying vegetables."},
                {"qNum": 7, "item": "Luke", "correct": "Park", "script": "His picture was of some people in the park having a picnic."},
                {"qNum": 8, "item": "Mary", "correct": "Sports centre (pool)", "script": "She went to the sports centre and drew some children having a swimming lesson."},
                {"qNum": 9, "item": "Patrick", "correct": "Bank", "script": "He saw someone cleaning windows in the bank and he stopped to draw that."},
                {"qNum": 10, "item": "Christina", "correct": "Café", "script": "Sitting at a table having a drink, she was drawing a waiter talking to a customer."}
            ]
        }
    },
    {
        "id": "ket6_t2",
        "book": "KET 6",
        "test": "Test 2",
        "title": "KET 6 – Test 2 (Mun English)",
        "videoId": "DkwDyhNRUFQ",
        "url": "https://www.youtube.com/watch?v=DkwDyhNRUFQ",
        "p1Start": 0,
        "p2Start": 356,
        "p2End": 526,
        "ansStart": 1174,
        "part1": [
            {
                "qNum": 1,
                "question": "Which day is the man's appointment?",
                "options": ["Thursday", "Friday", "Monday"],
                "correct": "Monday",
                "script": "Not free tomorrow [Thursday]... Friday afternoon? If not it will have to be Monday morning. — I can't come any afternoon. I'll have to have the morning appointment then."
            },
            {
                "qNum": 2,
                "question": "What is the woman going to eat?",
                "options": ["Chicken and salad", "Soup", "Sandwiches"],
                "correct": "Chicken and salad",
                "script": "I'm going to have chicken and salad... — I think I'll have the same as you."
            },
            {
                "qNum": 3,
                "question": "Which train will the woman take?",
                "options": ["11:30", "12:45", "14:15 (2:15)"],
                "correct": "12:45",
                "script": "Too late for 11:30. The next one is 12:45 (change trains)... — I don't mind changing trains."
            },
            {
                "qNum": 4,
                "question": "How much did the man pay for the camera?",
                "options": ["£150", "£160", "£175"],
                "correct": "£160",
                "script": "This was £175, but the man in the shop took £15 off the price... £160 is still a lot of money."
            },
            {
                "qNum": 5,
                "question": "Which race did the girl win?",
                "options": ["Bicycle race", "Swimming race", "800m running race"],
                "correct": "Bicycle race",
                "script": "I saw you come first in your bicycle race... — Yes, but I was second in swimming."
            }
        ],
        "part2": {
            "instruction": "Listen to Rosie talking to a friend about places for a party. What is the problem with each place?",
            "leftLabel": "Place",
            "rightLabel": "Problem",
            "example": {"item": "University Hotel", "match": "Old"},
            "options": ["Old", "Closed (new kitchen)", "Dirty (not clean)", "No free rooms", "Too expensive", "Too small (not big enough)", "Too cold", "Too dark"],
            "items": [
                {"qNum": 6, "item": "Brown's Café", "correct": "Closed (new kitchen)", "script": "They're putting in a new kitchen so they won't be open for 2 months."},
                {"qNum": 7, "item": "Rivers Hotel", "correct": "Dirty (not clean)", "script": "It's quite warm now, but it's not very clean."},
                {"qNum": 8, "item": "Bridge Restaurant", "correct": "No free rooms", "script": "The problem is none of their rooms is free on my birthday."},
                {"qNum": 9, "item": "Garden House", "correct": "Too expensive", "script": "Is it expensive? — Not really, but the Garden House is."},
                {"qNum": 10, "item": "Opera Café", "correct": "Too small (not big enough)", "script": "It's fine for a dinner, but it's not big enough for a party."}
            ]
        }
    },
    {
        "id": "ket6_t3",
        "book": "KET 6",
        "test": "Test 3",
        "title": "KET 6 – Test 3 (Mun English)",
        "videoId": "BKUXk40X288",
        "url": "https://www.youtube.com/watch?v=BKUXk40X288",
        "p1Start": 0,
        "p2Start": 293,
        "p2End": 473,
        "ansStart": 1090,
        "part1": [
            {
                "qNum": 1,
                "question": "Where is the photograph now?",
                "options": ["Wall next to the window", "Above the cupboard", "Next to the phone"],
                "correct": "Wall next to the window",
                "script": "I put it on the wall next to the window... — Let's leave it where it is. — Okay then."
            },
            {
                "qNum": 2,
                "question": "When can Susie come to dinner?",
                "options": ["Saturday 9th", "Saturday 16th", "Saturday 23rd"],
                "correct": "Saturday 9th",
                "script": "The 9th is fine, we're away from the 16th until the 23rd."
            },
            {
                "qNum": 3,
                "question": "Where did Jane go on holiday?",
                "options": ["Camping in a tent", "Apartment by the beach", "In the mountains"],
                "correct": "Apartment by the beach",
                "script": "We stayed with my Aunt Vera, she lives in an apartment by the beach."
            },
            {
                "qNum": 4,
                "question": "What has Maria hurt?",
                "options": ["Her neck", "Her arm", "Her hand"],
                "correct": "Her arm",
                "script": "I've got a terrible pain in my arm, not my neck."
            },
            {
                "qNum": 5,
                "question": "What time will Clare meet Jack at the station?",
                "options": ["4:30", "5:45 (quarter to six)", "6:15"],
                "correct": "5:45 (quarter to six)",
                "script": "The train leaves London at half past four, so you should be here at quarter to six — it takes 1 hour and 15 minutes."
            }
        ],
        "part2": {
            "instruction": "Listen to Diana talking to a friend about the days they can do some courses. Which course is on each day?",
            "leftLabel": "Day",
            "rightLabel": "Course",
            "example": {"item": "Monday", "match": "Guitar / music"},
            "options": ["Guitar / music", "Cooking (easy meals)", "Cinema / films", "Business & computers", "Astronomy (moon & stars)", "Art / painting", "Photography", "History"],
            "items": [
                {"qNum": 6, "item": "Tuesday", "correct": "Cooking (easy meals)", "script": "A course to teach you how to make easy meals from different parts of the world."},
                {"qNum": 7, "item": "Wednesday", "correct": "Cinema / films", "script": "That class is about the cinema in Italy and France."},
                {"qNum": 8, "item": "Thursday", "correct": "Business & computers", "script": "Looking at different companies around the world... you spend a lot of time on the college computers."},
                {"qNum": 9, "item": "Friday", "correct": "Astronomy (moon & stars)", "script": "You learn about the moon and all the different stars."},
                {"qNum": 10, "item": "Saturday", "correct": "Art / painting", "script": "You can learn about the lives and work of the world's greatest painters."}
            ]
        }
    },
    {
        "id": "ket6_t4",
        "book": "KET 6",
        "test": "Test 4",
        "title": "KET 6 – Test 4 (Mun English)",
        "videoId": "QV3kq-iPGu0",
        "url": "https://www.youtube.com/watch?v=QV3kq-iPGu0",
        "p1Start": 0,
        "p2Start": 306,
        "p2End": 457,
        "ansStart": 1071,
        "part1": [
            {
                "qNum": 1,
                "question": "What is the man going to take to the repair shop?",
                "options": ["Desk lamp", "CD player", "Television"],
                "correct": "CD player",
                "script": "Then I'm going to the repair shop, my CD player is broken."
            },
            {
                "qNum": 2,
                "question": "How will Nancy and Joe get to the sports centre?",
                "options": ["By car", "By bus", "On foot (walking)"],
                "correct": "On foot (walking)",
                "script": "I think we should walk Joe... — I suppose you're right."
            },
            {
                "qNum": 3,
                "question": "How much is the prize for the competition?",
                "options": ["£100", "£200", "£300"],
                "correct": "£200",
                "script": "I need £300 for my holiday. — How much can you win? — £200. I've already got £100."
            },
            {
                "qNum": 4,
                "question": "What will the weather be like tomorrow lunchtime?",
                "options": ["Rainy", "Foggy", "Windy"],
                "correct": "Windy",
                "script": "Fog early in the day, but it will go by the middle of the morning with winds from the east... the wind will get stronger through the day."
            },
            {
                "qNum": 5,
                "question": "What time will they leave home?",
                "options": ["7:30", "7:50 (ten to eight)", "8:15"],
                "correct": "7:50 (ten to eight)",
                "script": "It's 7:30 already. Be ready at 10 to 8, we should leave then."
            }
        ],
        "part2": {
            "instruction": "Listen to Ben talking to his wife about the clothes in his suitcase. Which clothes will he wear each day?",
            "leftLabel": "Day",
            "rightLabel": "Clothes",
            "example": {"item": "Sunday", "match": "Jeans"},
            "options": ["Jeans", "Suit", "Grey trousers", "Coat", "Swimming shorts", "Blue shirt", "Jacket", "Sweater"],
            "items": [
                {"qNum": 6, "item": "Monday", "correct": "Suit", "script": "On Monday I'm going to meet the company boss, so I'll need my suit then."},
                {"qNum": 7, "item": "Tuesday", "correct": "Grey trousers", "script": "Visiting a factory in the south so I've packed these grey trousers."},
                {"qNum": 8, "item": "Wednesday", "correct": "Coat", "script": "A jacket won't be warm enough. I've got my coat for that day."},
                {"qNum": 9, "item": "Thursday", "correct": "Swimming shorts", "script": "On Thursday I'll be by the sea so I'm taking my swimming shorts."},
                {"qNum": 10, "item": "Friday", "correct": "Blue shirt", "script": "I'll wear that blue shirt you gave me."}
            ]
        }
    },
    {
        "id": "ket7_t1",
        "book": "KET 7",
        "test": "Test 1",
        "title": "KET 7 – Test 1 (Mun English)",
        "videoId": "AlrHio-ATNg",
        "url": "https://www.youtube.com/watch?v=AlrHio-ATNg",
        "p1Start": 0,
        "p2Start": 280,
        "p2End": 461,
        "ansStart": 1060,
        "part1": [
            {
                "qNum": 1,
                "question": "Which T-shirt does the woman buy?",
                "options": ["T-shirt with a flower (£8)", "T-shirt with stars (£7)", "Plain T-shirt (£10)"],
                "correct": "T-shirt with a flower (£8)",
                "script": "We've got this one with a flower on for £8 and some with stars on for £7. — I'll take the first one you showed me."
            },
            {
                "qNum": 2,
                "question": "When is the girl's swimming lesson next week?",
                "options": ["9:00", "10:00", "11:00"],
                "correct": "11:00",
                "script": "There's a swimming competition from 9:00 and it won't finish until 11:00... All lessons will start as soon as the competition finishes."
            },
            {
                "qNum": 3,
                "question": "Which bus stop does the woman need?",
                "options": ["In front of the supermarket", "By the sports centre", "By the train station (West Street)"],
                "correct": "By the train station (West Street)",
                "script": "The one you want is by the train station on West Street."
            },
            {
                "qNum": 4,
                "question": "Which is the man's raincoat?",
                "options": ["Long with a belt", "Short without a belt", "Short with a belt"],
                "correct": "Short without a belt",
                "script": "Mine's short, I lost the belt so it hasn't got one."
            },
            {
                "qNum": 5,
                "question": "Which is the office manager?",
                "options": ["Short hair, no glasses", "Long hair with glasses", "Short hair with glasses"],
                "correct": "Short hair, no glasses",
                "script": "With the short hair. When I last saw her her hair was long, and didn't she wear glasses as well? — Yes she did, she looks quite different now."
            }
        ],
        "part2": {
            "instruction": "Listen to Amy and James talking about planning a birthday party. What job is each person going to do?",
            "leftLabel": "Person",
            "rightLabel": "Job",
            "example": {"item": "Chris", "match": "Make the cake"},
            "options": ["Make the cake", "Book a room", "Call / invite friends", "Plan the music", "Bring drinks (juice & lemonade)", "Buy a present (earrings)", "Put up balloons", "Tidy the room"],
            "items": [
                {"qNum": 6, "item": "Amy", "correct": "Book a room", "script": "I found a nice room above a restaurant and I'm booking it tomorrow."},
                {"qNum": 7, "item": "James", "correct": "Call / invite friends", "script": "I'm going to call all Sally's friends and ask them to come to the party."},
                {"qNum": 8, "item": "Claire", "correct": "Plan the music", "script": "If she's free she can put up some balloons. — She's thinking about the music actually."},
                {"qNum": 9, "item": "Tom", "correct": "Bring drinks (juice & lemonade)", "script": "This time he's bringing juice and lemonade."},
                {"qNum": 10, "item": "Jane", "correct": "Buy a present (earrings)", "script": "She's getting a pair of earrings we can all give Sally for her birthday."}
            ]
        }
    },
    {
        "id": "ket7_t2",
        "book": "KET 7",
        "test": "Test 2",
        "title": "KET 7 – Test 2 (Mun English)",
        "videoId": "PA_rGxrgImI",
        "url": "https://www.youtube.com/watch?v=PA_rGxrgImI",
        "p1Start": 0,
        "p2Start": 271,
        "p2End": 440,
        "ansStart": 1046,
        "part1": [
            {
                "qNum": 1,
                "question": "What does the woman order?",
                "options": ["Burger and salad", "Burger and chips", "Burger, salad and chips"],
                "correct": "Burger, salad and chips",
                "script": "You can have it with salad or chips. If you'd like both it's a bit extra. — I'll do that, I don't mind paying a bit more."
            },
            {
                "qNum": 2,
                "question": "What size boots is the woman going to try on next?",
                "options": ["37", "38", "39"],
                "correct": "38",
                "script": "I've tried them in a 37, too small... 38 or 39? — I think the 39 will be too big."
            },
            {
                "qNum": 3,
                "question": "Where will the man get off the bus?",
                "options": ["By the supermarket", "Next to the park", "At the college"],
                "correct": "Next to the park",
                "script": "I've got plenty of time, so the stop by the park is best."
            },
            {
                "qNum": 4,
                "question": "How many books does the boy want to borrow now?",
                "options": ["2 books", "3 books", "6 books"],
                "correct": "3 books",
                "script": "Can I borrow these three books please? (He already has 6 and is returning 2.)"
            },
            {
                "qNum": 5,
                "question": "What job does Mark's brother do?",
                "options": ["Receptionist", "Waiter", "Chef"],
                "correct": "Waiter",
                "script": "He's not a receptionist anymore... He's a waiter at the moment and hopes to be a chef one day."
            }
        ],
        "part2": {
            "instruction": "Listen to Emily and John talking about activities they did last weekend. Which activity did each person do?",
            "leftLabel": "Person",
            "rightLabel": "Activity",
            "example": {"item": "John", "match": "Fishing"},
            "options": ["Fishing", "Cycling", "Tennis", "Skateboarding", "Football", "Table tennis", "Sailing", "Basketball"],
            "items": [
                {"qNum": 6, "item": "Pete", "correct": "Cycling", "script": "I saw Pete on his bike a lot, he went all the way to the beach."},
                {"qNum": 7, "item": "Emily", "correct": "Tennis", "script": "What did you do Emily? — I played tennis with my brother."},
                {"qNum": 8, "item": "Jenny", "correct": "Skateboarding", "script": "She was busy at the park, there was a skateboarding competition."},
                {"qNum": 9, "item": "Joe", "correct": "Football", "script": "He broke his leg playing football."},
                {"qNum": 10, "item": "Andy", "correct": "Table tennis", "script": "He played a lot of table tennis this weekend."}
            ]
        }
    },
    {
        "id": "ket7_t3",
        "book": "KET 7",
        "test": "Test 3",
        "title": "KET 7 – Test 3 (Mun English)",
        "videoId": "zT6L0YukxXE",
        "url": "https://www.youtube.com/watch?v=zT6L0YukxXE",
        "p1Start": 0,
        "p2Start": 287,
        "p2End": 486,
        "ansStart": 1069,
        "part1": [
            {
                "qNum": 1,
                "question": "What instrument is Edward learning to play?",
                "options": ["Piano", "Guitar", "Drums"],
                "correct": "Guitar",
                "script": "I hear you're still learning the guitar. It's a pity you stopped learning the piano... want to play the drums."
            },
            {
                "qNum": 2,
                "question": "What will Anna have for breakfast today?",
                "options": ["Cereal and fruit", "Omelette", "Bread and jam"],
                "correct": "Bread and jam",
                "script": "Sorry, I've just eaten the last egg. Do you want some bread and jam instead? — Well okay, I suppose so."
            },
            {
                "qNum": 3,
                "question": "How much is the watch?",
                "options": ["€18", "€20", "€22"],
                "correct": "€18",
                "script": "That one's in the sale, it's €18 now. Full price was €22 until this morning."
            },
            {
                "qNum": 4,
                "question": "What does Mandy's brother do?",
                "options": ["Receptionist", "Student", "Teacher"],
                "correct": "Teacher",
                "script": "He finished studying last year and they asked him to teach some classes."
            },
            {
                "qNum": 5,
                "question": "Who is coming to stay this weekend?",
                "options": ["Friend Josh", "Auntie Susie & her baby", "Grandma"],
                "correct": "Auntie Susie & her baby",
                "script": "Auntie Susie is coming with her baby and you'll want to spend some time with your new cousin."
            }
        ],
        "part2": {
            "instruction": "Listen to Sally and her father about a computer course. How many free places are there on each day?",
            "leftLabel": "Day",
            "rightLabel": "Free places",
            "example": {"item": "Monday", "match": "3"},
            "options": ["0 (Full)", "1", "2", "3", "4", "5", "6", "7"],
            "items": [
                {"qNum": 6, "item": "Tuesday", "correct": "0 (Full)", "script": "Oh dear, the course is full that day."},
                {"qNum": 7, "item": "Wednesday", "correct": "5", "script": "It says seven places are taken and there are five left."},
                {"qNum": 8, "item": "Thursday", "correct": "1", "script": "Thursday, only one left and you need two places."},
                {"qNum": 9, "item": "Friday", "correct": "2", "script": "They've only got room for two more students."},
                {"qNum": 10, "item": "Saturday", "correct": "4", "script": "In smaller groups of six and there is space for four more people."}
            ]
        }
    },
    {
        "id": "ket7_t4",
        "book": "KET 7",
        "test": "Test 4",
        "title": "KET 7 – Test 4 (Mun English)",
        "videoId": "uYgV8jhSuaw",
        "url": "https://www.youtube.com/watch?v=uYgV8jhSuaw",
        "p1Start": 0,
        "p2Start": 300,
        "p2End": 509,
        "ansStart": 1111,
        "part1": [
            {
                "qNum": 1,
                "question": "How will they travel to the pop concert?",
                "options": ["By car", "By bus", "By taxi"],
                "correct": "By bus",
                "script": "What about the bus? I think it stops near the stadium. — Great idea, and it'll be much cheaper than a taxi."
            },
            {
                "qNum": 2,
                "question": "What was the weather like on Beth's holiday?",
                "options": ["Sunny", "Cloudy", "Rainy"],
                "correct": "Cloudy",
                "script": "It was more cloudy than it usually is in July... At least it didn't rain."
            },
            {
                "qNum": 3,
                "question": "Where has the teacher put the dictionaries?",
                "options": ["On the shelf (classroom)", "In the library", "In the café"],
                "correct": "In the library",
                "script": "I've moved them to the library, Peter. Students were leaving them in the café."
            },
            {
                "qNum": 4,
                "question": "Where did Paul go running yesterday?",
                "options": ["Through the farmers' fields", "Through the woods", "By the river"],
                "correct": "Through the woods",
                "script": "I followed a path through the woods, it was quite wet. The path by the river was closed."
            },
            {
                "qNum": 5,
                "question": "What does Karen still need to get for the school play?",
                "options": ["Black hat", "Sunglasses", "Long coat"],
                "correct": "Sunglasses",
                "script": "I've got a dark hat already, but can I take your sunglasses? — Fine, with your long coat you'll have a great costume."
            }
        ],
        "part2": {
            "instruction": "Listen to Gemma telling a friend about her visits to different countries. What did she like most about each country?",
            "leftLabel": "Country",
            "rightLabel": "Favourite thing",
            "example": {"item": "France", "match": "Weather"},
            "options": ["Weather", "Shopping", "Food / meals", "Countryside", "Zoo", "Hotel", "Beach", "Mountains"],
            "items": [
                {"qNum": 6, "item": "Italy", "correct": "Shopping", "script": "What did you like most about Italy? — The shopping, my mum bought me a cool swimming costume."},
                {"qNum": 7, "item": "Mexico", "correct": "Food / meals", "script": "We had some amazing meals there. I enjoyed that more than being on the beach."},
                {"qNum": 8, "item": "India", "correct": "Countryside", "script": "Then we visited the countryside in the north. I loved being there."},
                {"qNum": 9, "item": "Australia", "correct": "Zoo", "script": "We visited a famous zoo, that was the best part of the trip."},
                {"qNum": 10, "item": "Canada", "correct": "Hotel", "script": "The mountains are beautiful, but I loved being at our hotel most."}
            ]
        }
    }
]

# Validate all 12 tests strictly
assert len(KET_LISTENING_TESTS) == 12
for t in KET_LISTENING_TESTS:
    assert t["p1Start"] < t["p2Start"] < t["p2End"] < t["ansStart"], f"Bad timestamps in {t['id']}"
    assert len(t["part1"]) == 5, f"Bad p1 count in {t['id']}"
    for q in t["part1"]:
        assert q["correct"] in q["options"], f"Correct not in options: {t['id']} Q{q['qNum']}"
    p2 = t["part2"]
    assert p2["example"]["match"] in p2["options"], f"Ex not in opts: {t['id']}"
    assert len(p2["items"]) == 5, f"Bad p2 count in {t['id']}"
    for it in p2["items"]:
        assert it["correct"] in p2["options"], f"P2 correct not in options: {t['id']} Q{it['qNum']}"
    assert len(set(p2["options"])) == 8, f"Options not 8 unique in {t['id']}"

# Clearly labeled small sample R&W set so the 60-min mock flow works out of the box
# until Đại imports their actual 225-question TACB1 R&W dataset.
SAMPLE_RW_DATA = [
    {"part": "Part 3 – Odd One Out", "question": "Choose the word whose underlined part is pronounced differently (hoặc từ khác loại) [MẪU]:", "options": ["book", "cook", "food", "look"], "correct": 2, "explain": "'food' phát âm /uː/, các từ còn lại phát âm /ʊ/."},
    {"part": "Part 3 – Odd One Out", "question": "Choose the odd one out [MẪU]:", "options": ["teacher", "doctor", "engineer", "hospital"], "correct": 3, "explain": "'hospital' là nơi chốn, ba từ còn lại là nghề nghiệp."},
    {"part": "Part 3 – Odd One Out", "question": "Choose the odd one out [MẪU]:", "options": ["usually", "always", "never", "yesterday"], "correct": 3, "explain": "'yesterday' là trạng từ chỉ thời gian quá khứ, ba từ còn lại là trạng từ tần suất."},
    {"part": "Part 4 – Fill the Text", "passage": "Last weekend, Nam (1) ______ to Ha Long Bay with his family. They stayed in a small hotel near the (2) ______ and ate fresh seafood every day.", "question": "Blank (1): Last weekend, Nam ______ to Ha Long Bay with his family. [MẪU]", "options": ["go", "goes", "went", "going"], "correct": 2, "explain": "'Last weekend' → thì quá khứ đơn, động từ quá khứ của 'go' là 'went'."},
    {"part": "Part 4 – Fill the Text", "passage": "Last weekend, Nam (1) ______ to Ha Long Bay with his family. They stayed in a small hotel near the (2) ______ and ate fresh seafood every day.", "question": "Blank (2): They stayed in a small hotel near the ______. [MẪU]", "options": ["beach", "kitchen", "library", "airport"], "correct": 0, "explain": "Đi Vịnh Hạ Long và ăn hải sản → gần bãi biển (beach)."},
    {"part": "Part 5 – Rewrite Sentences", "question": "Rewrite: 'This laptop is more expensive than my old one.' → 'My old laptop is ______.' [MẪU]", "options": ["cheaper than this one", "more cheap than this one", "the cheapest than this one", "as expensive than this one"], "correct": 0, "explain": "So sánh ngược: expensive → cheaper than."},
    {"part": "Part 5 – Rewrite Sentences", "question": "Rewrite: 'Why don't we take the bus to school?' → 'How about ______?' [MẪU]", "options": ["take the bus to school", "to take the bus to school", "taking the bus to school", "took the bus to school"], "correct": 2, "explain": "Cấu trúc gợi ý: How about + V-ing."},
    {"part": "Part 6 – Complete Sentences", "question": "Complete: 'If it ______ tomorrow, we will stay at home.' [MẪU]", "options": ["rain", "rains", "rained", "will rain"], "correct": 1, "explain": "Câu điều kiện loại 1: If + S + V(s/es), S + will + V."},
    {"part": "Part 6 – Complete Sentences", "question": "Complete: 'There ______ two books on the desk.' [MẪU]", "options": ["is", "are", "was", "has"], "correct": 1, "explain": "Chủ ngữ số nhiều 'two books' ở hiện tại dùng 'are'."},
    {"part": "Part 7 – Rearrange Sentences", "question": "Rearrange: 'every / English / studies / day / Minh / .' [MẪU]", "options": ["Minh studies English every day.", "English studies Minh every day.", "Minh every day studies English.", "Studies Minh English every day."], "correct": 0, "explain": "Trật tự chuẩn: Chủ ngữ + Động từ + Tân ngữ + Trạng ngữ thời gian."},
    {"part": "Part 7 – Rearrange Sentences", "question": "Rearrange: 'going / I / am / to / tomorrow / visit / my uncle / .' [MẪU]", "options": ["I am going visit to my uncle tomorrow.", "I am going to visit my uncle tomorrow.", "Going I am to visit my uncle tomorrow.", "Tomorrow I going am to visit my uncle."], "correct": 1, "explain": "Cấu trúc tương lai gần: S + am/is/are + going to + V."}
]

print(f"Validated {len(KET_LISTENING_TESTS)} listening tests ({len(KET_LISTENING_TESTS)*10} questions) and {len(SAMPLE_RW_DATA)} sample R&W questions.")

ket_json = json.dumps(KET_LISTENING_TESTS, ensure_ascii=False)
rw_json = json.dumps(SAMPLE_RW_DATA, ensure_ascii=False)

html_template = r"""<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Thi Thử TACB1 – 60 Phút (Listening KET 5-7 P1&amp;2 → Reading &amp; Writing)</title>
<style>
  :root {
    --bg: #f4f6fb;
    --surface: #ffffff;
    --surface-2: #eef2f8;
    --border: #d9e0ec;
    --text: #182230;
    --muted: #5b697d;
    --primary: #274c9c;
    --primary-hover: #1e3d80;
    --primary-soft: #e8eefb;
    --accent: #0e7490;
    --ok: #15803d;
    --ok-bg: #e7f6ec;
    --bad: #b91c1c;
    --bad-bg: #fdecec;
    --warn: #b45309;
    --warn-bg: #fef3dc;
    --shadow: 0 6px 24px rgba(15, 23, 42, 0.07);
    --radius: 14px;
  }
  [data-theme="dark"] {
    --bg: #0f1724;
    --surface: #172133;
    --surface-2: #1f2d44;
    --border: #2c3e5a;
    --text: #eef3fb;
    --muted: #98a9c4;
    --primary: #5b87f5;
    --primary-hover: #4774e8;
    --primary-soft: #1f3157;
    --accent: #38bdf8;
    --ok: #4ade80;
    --ok-bg: #133322;
    --bad: #f87171;
    --bad-bg: #3b191d;
    --warn: #fbbf24;
    --warn-bg: #382a10;
    --shadow: 0 8px 28px rgba(0, 0, 0, 0.35);
  }
  * { box-sizing: border-box; }
  html, body {
    margin: 0; padding: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
    background: var(--bg); color: var(--text);
    line-height: 1.5;
  }
  a { color: var(--primary); }
  button, select, input, textarea { font-family: inherit; font-size: 15px; }

  /* Top sticky header */
  .topbar {
    position: sticky; top: 0; z-index: 50;
    background: var(--surface); border-bottom: 1px solid var(--border);
    box-shadow: 0 2px 10px rgba(0,0,0,0.04);
  }
  .topbar-inner {
    max-width: 1120px; margin: 0 auto; padding: 10px 16px;
    display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap;
  }
  .brand {
    display: flex; align-items: center; gap: 10px; font-weight: 700; font-size: 16px;
    cursor: pointer;
  }
  .brand-badge {
    background: var(--primary); color: #fff; padding: 4px 9px; border-radius: 8px;
    font-size: 12px; letter-spacing: 0.4px;
  }
  .top-controls { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
  .timer-pill {
    font-variant-numeric: tabular-nums; font-weight: 700; font-size: 15px;
    padding: 6px 12px; border-radius: 999px; background: var(--primary-soft); color: var(--primary);
    border: 1px solid var(--border);
  }
  .timer-pill.danger { background: var(--bad-bg); color: var(--bad); border-color: var(--bad); animation: pulse 1.2s infinite; }
  @keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.65; } }
  .stage-pill {
    font-size: 12.5px; font-weight: 600; padding: 5px 10px; border-radius: 999px;
    background: var(--surface-2); color: var(--muted); border: 1px solid var(--border);
  }
  .progress-line {
    height: 4px; width: 100%; background: var(--surface-2);
  }
  .progress-fill {
    height: 100%; width: 0%; background: var(--primary); transition: width 0.25s ease;
  }

  /* Layout */
  .container { max-width: 1120px; margin: 0 auto; padding: 20px 16px 60px; }
  .card {
    background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius);
    padding: 20px; box-shadow: var(--shadow); margin-bottom: 18px;
  }
  .card h2 { margin: 0 0 10px; font-size: 20px; }
  .card h3 { margin: 0 0 8px; font-size: 16.5px; }
  .muted { color: var(--muted); font-size: 13.5px; }
  .small { font-size: 12.5px; }

  /* Buttons */
  .btn {
    border: 1px solid var(--border); background: var(--surface); color: var(--text);
    padding: 9px 15px; border-radius: 10px; font-weight: 600; cursor: pointer;
    display: inline-flex; align-items: center; justify-content: center; gap: 6px;
    transition: all 0.15s ease;
  }
  .btn:hover:not(:disabled) { background: var(--surface-2); }
  .btn:disabled { opacity: 0.5; cursor: not-allowed; }
  .btn-primary { background: var(--primary); color: #fff; border-color: var(--primary); }
  .btn-primary:hover:not(:disabled) { background: var(--primary-hover); }
  .btn-ok { background: var(--ok); color: #fff; border-color: var(--ok); }
  .btn-danger { background: var(--bad); color: #fff; border-color: var(--bad); }
  .btn-ghost { background: transparent; border-color: transparent; color: var(--muted); padding: 7px 10px; }
  .btn-sm { padding: 6px 11px; font-size: 13.5px; border-radius: 8px; }
  .btn-lg { padding: 12px 22px; font-size: 16px; border-radius: 12px; }

  /* Home grid */
  .hero {
    background: linear-gradient(135deg, var(--primary) 0%, #1d356e 100%);
    color: #fff; border: none; padding: 26px 24px;
  }
  .hero h1 { margin: 0 0 8px; font-size: 26px; line-height: 1.25; }
  .hero p { margin: 0; opacity: 0.92; max-width: 720px; }
  .hero-badges { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 14px; }
  .hero-badge {
    background: rgba(255,255,255,0.16); color: #fff; padding: 4px 11px;
    border-radius: 999px; font-size: 12.5px; font-weight: 600;
  }

  .grid-2 { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; }
  .grid-3 { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; }
  @media (max-width: 760px) {
    .grid-2, .grid-3 { grid-template-columns: 1fr; }
    .hero h1 { font-size: 21px; }
    .card { padding: 16px; }
  }

  .field { margin-bottom: 12px; }
  .field label { display: block; font-size: 13.5px; font-weight: 600; margin-bottom: 5px; }
  .field select, .field input[type="number"], .field input[type="text"], .field textarea {
    width: 100%; padding: 9px 11px; border-radius: 9px;
    border: 1px solid var(--border); background: var(--surface); color: var(--text);
  }
  .check-row {
    display: flex; align-items: flex-start; gap: 8px; font-size: 14px; margin-bottom: 8px; cursor: pointer;
  }
  .check-row input { margin-top: 3px; width: 16px; height: 16px; }

  .alert {
    padding: 12px 14px; border-radius: 10px; font-size: 13.5px; margin-bottom: 14px;
    border: 1px solid transparent;
  }
  .alert-warn { background: var(--warn-bg); color: var(--warn); border-color: rgba(180,83,9,0.28); }
  .alert-ok { background: var(--ok-bg); color: var(--ok); border-color: rgba(21,128,61,0.28); }
  .alert-info { background: var(--primary-soft); color: var(--primary); border-color: rgba(39,76,156,0.2); }

  /* Tabs */
  .tabs { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 14px; border-bottom: 1px solid var(--border); padding-bottom: 10px; }
  .tab-btn {
    padding: 7px 13px; border-radius: 9px; border: 1px solid transparent;
    background: var(--surface-2); color: var(--muted); font-weight: 600; font-size: 13.5px; cursor: pointer;
  }
  .tab-btn.active { background: var(--primary); color: #fff; }

  /* Exam Workspace */
  .exam-layout { display: grid; grid-template-columns: 1fr 290px; gap: 18px; align-items: start; }
  @media (max-width: 920px) {
    .exam-layout { grid-template-columns: 1fr; }
    .palette-card { order: 2; }
  }
  .sticky-side { position: sticky; top: 76px; }

  /* Video player box */
  .video-wrap {
    position: relative; width: 100%; aspect-ratio: 16 / 9; background: #000;
    border-radius: 12px; overflow: hidden; margin-bottom: 10px;
  }
  .video-wrap iframe, .video-wrap > div {
    position: absolute; inset: 0; width: 100%; height: 100%;
  }
  .audio-bar { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; margin-bottom: 6px; }
  .speed-sel { padding: 5px 8px; border-radius: 8px; border: 1px solid var(--border); background: var(--surface); color: var(--text); font-size: 13px; }

  /* Question cards */
  .q-card {
    background: var(--surface); border: 1px solid var(--border); border-radius: 12px;
    padding: 16px; margin-bottom: 14px;
  }
  .q-card.flagged { border-color: var(--warn); }
  .q-card.correct-card { border-left: 5px solid var(--ok); }
  .q-card.wrong-card { border-left: 5px solid var(--bad); }
  .q-head { display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; margin-bottom: 10px; }
  .q-num {
    font-weight: 700; font-size: 13px; padding: 3px 9px; border-radius: 7px;
    background: var(--primary-soft); color: var(--primary); display: inline-block;
  }
  .q-part-tag {
    font-size: 12px; padding: 3px 8px; border-radius: 6px;
    background: var(--surface-2); color: var(--muted); font-weight: 600; margin-left: 6px;
  }
  .flag-btn {
    border: 1px solid var(--border); background: transparent; color: var(--muted);
    padding: 4px 9px; border-radius: 7px; cursor: pointer; font-size: 13px;
  }
  .flag-btn.active { background: var(--warn-bg); color: var(--warn); border-color: var(--warn); font-weight: 700; }
  .q-text { font-weight: 600; font-size: 15.5px; margin-bottom: 12px; }
  .passage-box {
    background: var(--surface-2); border-left: 4px solid var(--accent);
    padding: 12px 14px; border-radius: 8px; margin-bottom: 12px; font-size: 14.5px; white-space: pre-wrap;
  }

  .opt-list { display: flex; flex-direction: column; gap: 8px; }
  .opt-item {
    display: flex; align-items: center; gap: 10px; padding: 10px 12px;
    border: 1.5px solid var(--border); border-radius: 10px; cursor: pointer;
    background: var(--surface); transition: all 0.12s ease;
  }
  .opt-item:hover { border-color: var(--primary); background: var(--primary-soft); }
  .opt-item.selected { border-color: var(--primary); background: var(--primary-soft); font-weight: 600; }
  .opt-item.is-correct { border-color: var(--ok); background: var(--ok-bg); color: var(--ok); font-weight: 600; }
  .opt-item.is-wrong { border-color: var(--bad); background: var(--bad-bg); color: var(--bad); }
  .opt-letter {
    min-width: 26px; height: 26px; border-radius: 50%; display: inline-flex;
    align-items: center; justify-content: center; font-weight: 700; font-size: 13px;
    background: var(--surface-2); color: var(--text);
  }
  .opt-item.selected .opt-letter { background: var(--primary); color: #fff; }
  .opt-item.is-correct .opt-letter { background: var(--ok); color: #fff; }
  .opt-item.is-wrong .opt-letter { background: var(--bad); color: #fff; }

  /* Part 2 Matching */
  .p2-bank {
    display: flex; flex-wrap: wrap; gap: 6px; padding: 10px;
    background: var(--surface-2); border-radius: 10px; margin-bottom: 12px;
  }
  .p2-chip {
    font-size: 12.5px; padding: 4px 9px; border-radius: 999px;
    background: var(--surface); border: 1px solid var(--border); color: var(--text);
  }
  .p2-chip.used { opacity: 0.48; text-decoration: line-through; }
  .p2-row {
    display: grid; grid-template-columns: 190px 1fr auto; gap: 10px; align-items: center;
    padding: 10px 12px; border: 1px solid var(--border); border-radius: 10px; margin-bottom: 8px;
    background: var(--surface);
  }
  .p2-row.example-row { background: var(--surface-2); border-style: dashed; }
  @media (max-width: 600px) { .p2-row { grid-template-columns: 1fr; } }

  /* Palette */
  .palette-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 6px; margin-bottom: 10px; }
  .pal-btn {
    padding: 7px 0; border-radius: 7px; border: 1px solid var(--border);
    background: var(--surface-2); color: var(--text); font-weight: 600; font-size: 13px; cursor: pointer;
    position: relative;
  }
  .pal-btn.answered { background: var(--primary); color: #fff; border-color: var(--primary); }
  .pal-btn.flagged { outline: 2px solid var(--warn); outline-offset: 1px; }
  .pal-btn.flagged::after {
    content: ""; position: absolute; top: 2px; right: 2px; width: 6px; height: 6px;
    border-radius: 50%; background: var(--warn);
  }

  /* Results */
  .score-hero {
    display: grid; grid-template-columns: auto 1fr; gap: 20px; align-items: center;
  }
  @media (max-width: 600px) { .score-hero { grid-template-columns: 1fr; text-align: center; justify-items: center; } }
  .score-circle {
    width: 120px; height: 120px; border-radius: 50%;
    border: 8px solid var(--primary); display: flex; flex-direction: column;
    align-items: center; justify-content: center; background: var(--primary-soft);
  }
  .score-big { font-size: 30px; font-weight: 800; color: var(--primary); line-height: 1; }
  .score-sub { font-size: 12.5px; color: var(--muted); margin-top: 3px; }
  .stat-bar-row { margin-bottom: 10px; }
  .stat-bar-label { display: flex; justify-content: space-between; font-size: 13.5px; font-weight: 600; margin-bottom: 4px; }
  .stat-bar-bg { height: 10px; background: var(--surface-2); border-radius: 999px; overflow: hidden; }
  .stat-bar-fill { height: 100%; background: var(--primary); border-radius: 999px; }

  .explain-box {
    margin-top: 10px; padding: 10px 12px; border-radius: 8px;
    background: var(--surface-2); font-size: 13.5px; border-left: 3px solid var(--accent);
  }
  .table-wrap { overflow-x: auto; }
  table { width: 100%; border-collapse: collapse; font-size: 13.5px; }
  th, td { text-align: left; padding: 9px 10px; border-bottom: 1px solid var(--border); }
  th { background: var(--surface-2); font-weight: 700; }

  /* Modal */
  .modal-backdrop {
    position: fixed; inset: 0; background: rgba(0,0,0,0.52); z-index: 100;
    display: flex; align-items: center; justify-content: center; padding: 16px;
  }
  .modal-box {
    background: var(--surface); border-radius: 14px; max-width: 500px; width: 100%;
    padding: 22px; box-shadow: 0 20px 50px rgba(0,0,0,0.3); border: 1px solid var(--border);
  }
  .hidden { display: none !important; }
  .row-between { display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; }
  .mt-2 { margin-top: 10px; }
  .mt-3 { margin-top: 16px; }
  .mb-0 { margin-bottom: 0; }
  code.inline {
    background: var(--surface-2); padding: 2px 6px; border-radius: 5px; font-size: 12.5px;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  }
</style>
</head>
<body>

<header class="topbar">
  <div class="topbar-inner">
    <div class="brand" onclick="goHomeConfirm()" title="Về trang chủ">
      <span class="brand-badge">TACB1</span>
      <span>Thi Thử 60 Phút</span>
    </div>
    <div class="top-controls">
      <span id="stagePill" class="stage-pill hidden">Phần 1/2: Listening</span>
      <span id="timerPill" class="timer-pill hidden">60:00</span>
      <button id="themeBtn" class="btn btn-sm" onclick="toggleTheme()" title="Đổi giao diện sáng/tối">🌙</button>
    </div>
  </div>
  <div class="progress-line"><div id="progressFill" class="progress-fill"></div></div>
</header>

<main class="container">

  <!-- ================= HOME VIEW ================= -->
  <section id="view-home">
    <div class="card hero">
      <h1>Đề Thi Thử TACB1 – Liên Hoàn 60 Phút</h1>
      <p>Làm nối tiếp <strong>Listening (KET 5, 6, 7 – CHỈ Part 1 &amp; Part 2)</strong> → chuyển thẳng sang <strong>Reading &amp; Writing</strong> trong cùng một đồng hồ đếm ngược 60 phút, tự động chấm điểm, xem lại câu sai &amp; trích đoạn script.</p>
      <div class="hero-badges">
        <span class="hero-badge">12 đề Listening thật (KET 5–7 × 4 Test)</span>
        <span class="hero-badge">120 câu Part 1 &amp; 2 kèm Transcript &amp; Timestamp</span>
        <span class="hero-badge">Tự động lưu nháp &amp; Lịch sử làm bài</span>
        <span class="hero-badge">Sẵn sàng đẩy GitHub Pages</span>
      </div>
    </div>

    <div id="resumeBanner" class="alert alert-info hidden row-between">
      <span>Bạn đang có một bài thi dở dang được tự động lưu lại.</span>
      <div style="display:flex;gap:8px">
        <button class="btn btn-sm btn-primary" onclick="resumeSavedExam()">Tiếp tục làm bài</button>
        <button class="btn btn-sm" onclick="discardSavedExam()">Bỏ bài cũ</button>
      </div>
    </div>

    <div id="rwStatusBanner"></div>

    <div class="tabs">
      <button class="tab-btn active" onclick="switchHomeTab('mock', this)">🎯 Thi thử 60 phút</button>
      <button class="tab-btn" onclick="switchHomeTab('listen', this)">🎧 Luyện Nghe (KET 5–7 P1&amp;2)</button>
      <button class="tab-btn" onclick="switchHomeTab('rw', this)">📖 Luyện Reading &amp; Writing</button>
      <button class="tab-btn" onclick="switchHomeTab('import', this)">📥 Nạp bộ đề R&amp;W</button>
      <button class="tab-btn" onclick="switchHomeTab('history', this)">📊 Lịch sử &amp; Câu sai</button>
    </div>

    <!-- Tab 1: Full 60-min mock exam -->
    <div id="homeTab-mock" class="home-tab">
      <div class="grid-2">
        <div class="card">
          <h2>1. Cấu hình Phần Nghe (Part 1 &amp; 2)</h2>
          <div class="field">
            <label for="mockListenSelect">Chọn đề Listening (KET 5, 6, 7 – CHỈ lấy Part 1 &amp; 2):</label>
            <select id="mockListenSelect">
              <option value="random">🎲 Ngẫu nhiên 1 đề trong 12 đề (KET 5–7, Test 1–4)</option>
            </select>
          </div>
          <label class="check-row">
            <input type="checkbox" id="optLockListen" checked>
            <span><strong>Khóa phần Nghe sau khi chuyển sang Reading &amp; Writing</strong> (đúng kiểu thi thật nối tiếp 2 phần)</span>
          </label>
          <p class="muted small mb-0">Video YouTube (Mun English) sẽ tự động phát đúng khoảng Part 1 &amp; Part 2 và dừng trước Part 3.</p>
        </div>

        <div class="card">
          <h2>2. Cấu hình Phần Reading &amp; Writing &amp; Thời gian</h2>
          <div class="grid-2">
            <div class="field">
              <label for="mockMinutes">Thời gian làm bài (phút):</label>
              <input type="number" id="mockMinutes" min="5" max="180" value="60">
            </div>
            <div class="field">
              <label for="mockRwLimit">Số câu R&amp;W (0 = lấy toàn bộ):</label>
              <input type="number" id="mockRwLimit" min="0" max="500" value="0">
            </div>
          </div>
          <label class="check-row">
            <input type="checkbox" id="optShuffleRw">
            <span>Trộn thứ tự câu hỏi Reading &amp; Writing</span>
          </label>
          <label class="check-row">
            <input type="checkbox" id="optShuffleOpts">
            <span>Trộn thứ tự đáp án A/B/C/D (không áp dụng cho Part 2 ghép cặp)</span>
          </label>
        </div>
      </div>

      <div class="card row-between">
        <div>
          <h3 class="mb-0">Sẵn sàng bắt đầu bài thi thử liên hoàn?</h3>
          <div class="muted" id="mockSummaryText">Listening: 10 câu (Part 1 &amp; 2) → Reading &amp; Writing: ... câu | Thời gian: 60 phút</div>
        </div>
        <button class="btn btn-primary btn-lg" onclick="startMockExam()">🚀 Bắt đầu thi thử 60 phút</button>
      </div>
    </div>

    <!-- Tab 2: Practice Listening -->
    <div id="homeTab-listen" class="home-tab hidden">
      <div class="card">
        <h2>Chọn đề luyện Nghe (12 đề Mun English – CHỈ Part 1 &amp; Part 2)</h2>
        <p class="muted">Mỗi đề gồm 5 câu Part 1 + 5 câu Part 2 (có câu ví dụ 0 giống đề thi chuẩn KET). Sau khi nộp sẽ hiện script gốc và nút nhảy thẳng tới mục <em>Answer + Scripts</em> trên video.</p>
        <div id="listenCardsGrid" class="grid-3 mt-2"></div>
      </div>
    </div>

    <!-- Tab 3: Practice R&W -->
    <div id="homeTab-rw" class="home-tab hidden">
      <div class="card">
        <h2>Luyện riêng từng phần Reading &amp; Writing</h2>
        <div id="rwPracticeGrid" class="grid-3 mt-2"></div>
        <div class="mt-3">
          <button class="btn btn-primary" onclick="startRwPractice('ALL')">Làm toàn bộ bộ đề Reading &amp; Writing</button>
        </div>
      </div>
    </div>

    <!-- Tab 4: Importer -->
    <div id="homeTab-import" class="home-tab hidden">
      <div class="card">
        <h2>📥 Nạp code / bộ câu hỏi Reading &amp; Writing của bạn</h2>
        <p class="muted">Vì mã nguồn / 225 câu TACB1 phần Reading &amp; Writing chưa có sẵn ở đây, bạn có thể <strong>tải lên file <code class="inline">.html</code> / <code class="inline">.js</code> / <code class="inline">.json</code></strong> hoặc <strong>dán thẳng đoạn code chứa mảng câu hỏi</strong> vào bên dưới. Trình phân tích sẽ tự tách câu hỏi, lưu vĩnh viễn vào trình duyệt (<code class="inline">localStorage</code>) và cho phép bạn <strong>xuất lại 1 file HTML duy nhất đã gộp sẵn cả 2 phần</strong> để đẩy lên GitHub Pages!</p>

        <div class="grid-2 mt-2">
          <div class="field">
            <label for="rwFileInput">Cách 1 – Chọn file từ máy (.html, .js, .json, .txt):</label>
            <input type="file" id="rwFileInput" accept=".html,.htm,.js,.json,.txt" onchange="handleRwFileUpload(event)">
          </div>
          <div class="field">
            <label>Thao tác nhanh:</label>
            <div style="display:flex;gap:8px;flex-wrap:wrap">
              <button class="btn btn-sm" onclick="exportRwJson()">⬇ Xuất JSON R&amp;W</button>
              <button class="btn btn-sm btn-primary" onclick="exportMergedHtml()">📦 Xuất file HTML gộp sẵn (GitHub)</button>
              <button class="btn btn-sm" onclick="resetRwToSample()">↺ Về đề mẫu</button>
            </div>
          </div>
        </div>

        <div class="field">
          <label for="rwPasteBox">Cách 2 – Dán JSON / mảng JS (<code class="inline">const questions = [...]</code>) / văn bản dòng:</label>
          <textarea id="rwPasteBox" rows="8" placeholder='Ví dụ JSON chuẩn:
[
  {"part":"Part 3 – Odd One Out","question":"Choose the odd one out:","options":["cat","dog","bird","table"],"correct":3,"explain":"table là đồ vật"},
  {"part":"Part 4 – Fill the Text","passage":"Đoạn văn (tùy chọn)...","question":"She ___ to school.","options":["go","goes","going","gone"],"correct":"B","explain":"Chủ ngữ ngôi thứ 3 số ít"}
]

Hoặc dạng mỗi dòng (phân tách bằng dấu |):
Part 3 | Choose odd one out | cat | dog | bird | table | D | table là đồ vật'></textarea>
        </div>

        <div style="display:flex;gap:10px;flex-wrap:wrap;align-items:center">
          <button class="btn btn-primary" onclick="parseAndSaveRw()">Phân tích &amp; Lưu bộ đề R&amp;W</button>
          <span id="importMsg" class="muted"></span>
        </div>

        <div id="rwCurrentSummary" class="mt-3"></div>
      </div>
    </div>

    <!-- Tab 5: History & Wrong Bank -->
    <div id="homeTab-history" class="home-tab hidden">
      <div class="card">
        <div class="row-between">
          <h2>Ngân hàng câu sai tích lũy (<span id="wrongBankCount">0</span> câu)</h2>
          <div style="display:flex;gap:8px;flex-wrap:wrap">
            <button class="btn btn-primary btn-sm" id="btnRetryWrongBank" onclick="startWrongBankPractice()">Ôn lại câu sai</button>
            <button class="btn btn-sm" onclick="clearWrongBank()">Xóa kho câu sai</button>
          </div>
        </div>
        <p class="muted small mb-0">Mọi câu Listening hoặc Reading &amp; Writing bạn làm sai đều tự lưu lại tại đây để luyện riêng trước giờ thi.</p>
      </div>

      <div class="card">
        <div class="row-between">
          <h2>Lịch sử làm bài</h2>
          <button class="btn btn-sm" onclick="clearHistory()">Xóa lịch sử</button>
        </div>
        <div id="historyTableWrap" class="table-wrap mt-2"></div>
      </div>
    </div>
  </section>

  <!-- ================= EXAM VIEW ================= -->
  <section id="view-exam" class="hidden">
    <div class="exam-layout">
      <!-- Left Main Column -->
      <div>
        <!-- Stage Banner -->
        <div class="card row-between" style="padding:14px 18px">
          <div>
            <h2 id="examStageTitle" style="margin:0;font-size:18px">Phần 1/2: Listening</h2>
            <div id="examStageSubtitle" class="muted small">KET 5 – Test 1 (CHỈ Part 1 &amp; Part 2)</div>
          </div>
          <div style="display:flex;gap:8px;flex-wrap:wrap" id="examStageBtns"></div>
        </div>

        <!-- Listening Area -->
        <div id="listeningArea">
          <div class="card">
            <div class="row-between" style="margin-bottom:8px">
              <h3 style="margin:0">🎧 Audio / Video (Mun English – Tự dừng hết Part 2)</h3>
              <a id="ytExternalLink" href="#" target="_blank" rel="noopener" class="small">Mở trên YouTube ↗</a>
            </div>
            <div class="video-wrap">
              <div id="ytPlayerMount"></div>
            </div>
            <div class="audio-bar">
              <button class="btn btn-sm btn-primary" onclick="seekAndPlay('p1')">▶ Part 1 (00:00)</button>
              <button class="btn btn-sm" id="btnJumpP2" onclick="seekAndPlay('p2')">⏭ Part 2</button>
              <button class="btn btn-sm" onclick="seekRelative(-10)">↺ −10s</button>
              <button class="btn btn-sm" onclick="togglePlayPause()">⏯ Phát / Dừng</button>
              <select class="speed-sel" id="ytSpeedSel" onchange="setPlaybackRate(this.value)">
                <option value="0.85">0.85×</option>
                <option value="1" selected>1.0×</option>
                <option value="1.15">1.15×</option>
                <option value="1.25">1.25×</option>
              </select>
            </div>
            <div class="muted small">Gợi ý: Nếu mở file trực tiếp trên máy (`file://`) bị YouTube chặn trình phát nhúng, hãy bấm <em>“Mở trên YouTube ↗”</em> để nghe song song hoặc đẩy file lên <strong>GitHub Pages (HTTPS)</strong> là phát nhúng mượt 100%.</div>
          </div>

          <!-- Part 1 -->
          <div class="card">
            <h3>Part 1 – Questions 1–5 (Chọn đáp án đúng theo nội dung nghe)</h3>
            <p class="muted small">Đáp án hiển thị dạng chữ theo đúng nội dung hội thoại (đối chiếu tranh ngay trên video phía trên để không nhầm thứ tự hình A/B/C).</p>
            <div id="listenPart1Container"></div>
          </div>

          <!-- Part 2 -->
          <div class="card">
            <h3>Part 2 – Questions 6–10 (Matching / Ghép cặp)</h3>
            <p id="listenPart2Inst" class="muted"></p>
            <div class="small" style="font-weight:600;margin-bottom:6px">Ngân hàng lựa chọn (mục gạch ngang là đã chọn):</div>
            <div id="listenPart2Bank" class="p2-bank"></div>
            <div id="listenPart2Container"></div>
          </div>

          <!-- Transition CTA -->
          <div id="listenToRwFooter" class="card row-between">
            <div>
              <h3 class="mb-0">Đã xong phần Nghe (Part 1 &amp; 2)?</h3>
              <div class="muted small" id="listenFooterHint">Chuyển tiếp sang phần Reading &amp; Writing để làm nốt thời gian còn lại.</div>
            </div>
            <button id="btnProceedRw" class="btn btn-primary btn-lg" onclick="confirmGoToRw()">Sang Reading &amp; Writing ➔</button>
          </div>
        </div>

        <!-- Reading & Writing Area -->
        <div id="rwArea" class="hidden">
          <div class="card" style="padding:14px 16px">
            <div class="row-between">
              <div id="rwPartTabs" class="tabs" style="border:none;margin:0;padding:0"></div>
              <select id="rwViewModeSel" class="speed-sel" onchange="changeRwViewMode(this.value)">
                <option value="all">Hiện tất cả câu theo mục</option>
                <option value="single">Hiện từng câu (giống phòng thi)</option>
              </select>
            </div>
          </div>
          <div id="rwQuestionsContainer"></div>
          <div id="rwSingleNav" class="card row-between hidden">
            <button class="btn" id="btnPrevRw" onclick="moveRwSingle(-1)">← Câu trước</button>
            <span id="rwSingleCounter" class="muted"></span>
            <button class="btn btn-primary" id="btnNextRw" onclick="moveRwSingle(1)">Câu tiếp →</button>
          </div>
          <div class="card row-between">
            <div>
              <h3 class="mb-0">Hoàn thành bài thi?</h3>
              <div class="muted small">Kiểm tra bảng câu hỏi bên cạnh trước khi nộp bài.</div>
            </div>
            <button class="btn btn-ok btn-lg" onclick="confirmSubmitExam()">✅ Nộp bài &amp; Chấm điểm</button>
          </div>
        </div>
      </div>

      <!-- Right Sidebar / Question Palette -->
      <aside class="sticky-side">
        <div class="card palette-card">
          <div class="row-between" style="margin-bottom:8px">
            <h3 style="margin:0">Phiếu trả lời</h3>
            <span id="answeredCounter" class="small muted">0/0</span>
          </div>

          <div id="paletteListenBlock">
            <div class="small" style="font-weight:700;margin-bottom:6px;color:var(--primary)">🎧 Listening (1–10)</div>
            <div id="paletteListenGrid" class="palette-grid"></div>
          </div>

          <div id="paletteRwBlock" class="mt-2">
            <div class="small" style="font-weight:700;margin-bottom:6px;color:var(--accent)">📖 Reading &amp; Writing</div>
            <div id="paletteRwGrid" class="palette-grid"></div>
          </div>

          <div class="muted small mt-2">
            <span style="display:inline-block;width:10px;height:10px;background:var(--primary);border-radius:3px"></span> Đã chọn &nbsp;
            <span style="display:inline-block;width:10px;height:10px;background:var(--warn);border-radius:50%"></span> Đánh dấu
          </div>

          <div style="display:flex;flex-direction:column;gap:8px;margin-top:14px">
            <button id="sideSwitchBtn" class="btn btn-primary btn-sm hidden" onclick="confirmGoToRw()">Sang Reading &amp; Writing ➔</button>
            <button class="btn btn-ok btn-sm" onclick="confirmSubmitExam()">✅ Nộp bài ngay</button>
            <button class="btn btn-sm" onclick="goHomeConfirm()">← Thoát về trang chủ</button>
          </div>
        </div>
      </aside>
    </div>
  </section>

  <!-- ================= RESULT VIEW ================= -->
  <section id="view-result" class="hidden">
    <div class="card">
      <div class="score-hero">
        <div class="score-circle">
          <div id="resScale10" class="score-big">0.0</div>
          <div class="score-sub">/ 10 điểm</div>
        </div>
        <div>
          <h2 id="resHeadline" style="margin:0 0 6px">Kết quả bài làm</h2>
          <p id="resSubline" class="muted" style="margin:0 0 12px"></p>
          <div id="resBars"></div>
          <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:14px">
            <button class="btn btn-primary" onclick="retryWrongFromResult()" id="btnRetryWrongRes">🔁 Làm lại các câu sai</button>
            <button class="btn" onclick="startSameMockAgain()">🎲 Thi thử đề mới</button>
            <button class="btn" onclick="exportResultTxt()">⬇ Tải kết quả (.txt)</button>
            <button class="btn" onclick="goHome()">🏠 Về trang chủ</button>
          </div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="row-between">
        <h2 style="margin:0">Chi tiết đáp án &amp; Giải thích</h2>
        <div id="resAnsVideoBtnWrap"></div>
      </div>
      <div class="tabs mt-2" id="resultFilterTabs">
        <button class="tab-btn active" onclick="filterResults('all', this)">Tất cả</button>
        <button class="tab-btn" onclick="filterResults('wrong', this)">Câu sai</button>
        <button class="tab-btn" onclick="filterResults('correct', this)">Câu đúng</button>
        <button class="tab-btn" onclick="filterResults('blank', this)">Bỏ trống</button>
        <button class="tab-btn" onclick="filterResults('flagged', this)">Đã đánh dấu</button>
      </div>
      <div id="resultDetailList"></div>
    </div>
  </section>

</main>

<!-- Confirm Modal -->
<div id="modalBackdrop" class="modal-backdrop hidden">
  <div class="modal-box">
    <h3 id="modalTitle" style="margin-top:0">Xác nhận</h3>
    <p id="modalBody" class="muted"></p>
    <div style="display:flex;justify-content:flex-end;gap:10px;margin-top:18px">
      <button class="btn" onclick="closeModal()">Hủy</button>
      <button class="btn btn-primary" id="modalOkBtn">Đồng ý</button>
    </div>
  </div>
</div>

<!-- Data Blocks (Replace SAMPLE_RW_DATA directly or use Importer UI inside app!) -->
<script>
const KET_LISTENING_TESTS = __KET_JSON__;
const DEFAULT_SAMPLE_RW = __RW_JSON__;
</script>

<script>
/* ===================== STORAGE KEYS ===================== */
const LS_RW_KEY = "tacb1_custom_rw_v1";
const LS_RW_META = "tacb1_custom_rw_meta_v1";
const LS_HISTORY = "tacb1_history_v1";
const LS_WRONG = "tacb1_wrong_bank_v1";
const LS_DRAFT = "tacb1_draft_exam_v1";
const LS_THEME = "tacb1_theme_v1";

/* ===================== STATE ===================== */
let customRwData = null; // null => using DEFAULT_SAMPLE_RW
let rwData = [];
let exam = null;
let timerInterval = null;
let ytPlayer = null;
let ytApiReady = false;
let ytStopMonitor = null;
let lastResult = null;
let modalCallback = null;

/* ===================== INIT ===================== */
(function init() {
  const savedTheme = localStorage.getItem(LS_THEME);
  if (savedTheme === "dark") {
    document.documentElement.setAttribute("data-theme", "dark");
    document.getElementById("themeBtn").textContent = "☀️";
  }

  loadRwData();
  populateHome();
  checkDraftBanner();

  // Load YouTube IFrame API asynchronously
  const tag = document.createElement("script");
  tag.src = "https://www.youtube.com/iframe_api";
  document.head.appendChild(tag);
})();

window.onYouTubeIframeAPIReady = function () {
  ytApiReady = true;
  if (exam && exam.listenTest && exam.stage === "listen" && !document.getElementById("view-exam").classList.contains("hidden")) {
    mountYtPlayer(exam.listenTest);
  }
};

function toggleTheme() {
  const isDark = document.documentElement.getAttribute("data-theme") === "dark";
  document.documentElement.setAttribute("data-theme", isDark ? "light" : "dark");
  localStorage.setItem(LS_THEME, isDark ? "light" : "dark");
  document.getElementById("themeBtn").textContent = isDark ? "🌙" : "☀️";
}

function escapeHtml(s) {
  return String(s ?? "")
    .replace(/&/g, "&amp;").replace(/</g, "&lt;")
    .replace(/>/g, "&gt;").replace(/"/g, "&quot;");
}

function formatTime(sec) {
  sec = Math.max(0, Math.floor(sec));
  const m = Math.floor(sec / 60);
  const s = sec % 60;
  return String(m).padStart(2, "0") + ":" + String(s).padStart(2, "0");
}

function shuffleArr(arr) {
  const a = arr.slice();
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

/* ===================== MODAL ===================== */
function openModal(title, body, okLabel, onOk) {
  document.getElementById("modalTitle").textContent = title;
  document.getElementById("modalBody").innerHTML = body;
  const btn = document.getElementById("modalOkBtn");
  btn.textContent = okLabel || "Đồng ý";
  modalCallback = onOk;
  btn.onclick = () => {
    const cb = modalCallback;
    closeModal();
    if (cb) cb();
  };
  document.getElementById("modalBackdrop").classList.remove("hidden");
}
function closeModal() {
  document.getElementById("modalBackdrop").classList.add("hidden");
  modalCallback = null;
}

/* ===================== R&W DATA & IMPORTER ===================== */
function loadRwData() {
  try {
    const raw = localStorage.getItem(LS_RW_KEY);
    if (raw) {
      const parsed = JSON.parse(raw);
      if (Array.isArray(parsed) && parsed.length > 0) {
        customRwData = parsed;
        rwData = parsed;
        return;
      }
    }
  } catch (e) {}
  customRwData = null;
  rwData = DEFAULT_SAMPLE_RW.slice();
}

function getRwParts() {
  const map = {};
  rwData.forEach(q => {
    const p = q.part || "Reading & Writing";
    map[p] = (map[p] || 0) + 1;
  });
  return map;
}

function renderRwStatus() {
  const banner = document.getElementById("rwStatusBanner");
  const isCustom = !!customRwData;
  const parts = getRwParts();
  const partStr = Object.entries(parts).map(([k, v]) => `${k}: ${v}`).join(" • ");
  if (!isCustom) {
    banner.innerHTML = `<div class="alert alert-warn row-between">
      <span><strong>Đang dùng bộ đề Reading &amp; Writing MẪU (${rwData.length} câu)</strong> để test đủ quy trình 60 phút. Hãy bấm <strong>“Nạp bộ đề R&amp;W”</strong> để nhập file code / 225 câu TACB1 thật của bạn.</span>
      <button class="btn btn-sm btn-primary" onclick="jumpToImportTab()">Nạp đề R&amp;W ngay</button>
    </div>`;
  } else {
    banner.innerHTML = `<div class="alert alert-ok">
      <strong>Đã nạp bộ đề Reading &amp; Writing của bạn: ${rwData.length} câu</strong> (${escapeHtml(partStr)}).
    </div>`;
  }
  document.getElementById("mockSummaryText").textContent =
    `Listening: 10 câu (Part 1 & 2) → Reading & Writing: ${rwData.length} câu | Thời gian: ${document.getElementById("mockMinutes").value || 60} phút`;

  const cur = document.getElementById("rwCurrentSummary");
  if (cur) {
    cur.innerHTML = `<div class="alert ${isCustom ? "alert-ok" : "alert-info"} mb-0">
      <strong>Dữ liệu R&amp;W hiện tại (${isCustom ? "Bộ đề đã nạp" : "Bộ đề mẫu"} – ${rwData.length} câu):</strong><br>
      ${Object.entries(parts).map(([k, v]) => `• ${escapeHtml(k)}: <strong>${v}</strong> câu`).join("<br>")}
    </div>`;
  }

  // Practice R&W grid
  const pg = document.getElementById("rwPracticeGrid");
  pg.innerHTML = Object.entries(parts).map(([k, v]) => `
    <div class="card" style="margin:0;padding:14px">
      <div style="font-weight:700;margin-bottom:4px">${escapeHtml(k)}</div>
      <div class="muted small" style="margin-bottom:10px">${v} câu hỏi</div>
      <button class="btn btn-sm btn-primary" onclick="startRwPractice(${JSON.stringify(k).replace(/"/g, '&quot;')})">Luyện phần này</button>
    </div>`).join("");
}

function jumpToImportTab() {
  const btns = document.querySelectorAll(".tabs .tab-btn");
  switchHomeTab("import", btns[3]);
}

function handleRwFileUpload(ev) {
  const file = ev.target.files?.[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = () => {
    document.getElementById("rwPasteBox").value = reader.result || "";
    document.getElementById("importMsg").textContent = `Đã đọc file "${file.name}". Bấm "Phân tích & Lưu bộ đề R&W".`;
  };
  reader.readAsText(file, "UTF-8");
}

function normalizeAnswerIndex(ans, options) {
  if (!Array.isArray(options) || options.length === 0) return null;
  if (typeof ans === "number" && ans >= 0 && ans < options.length) return ans;
  const s = String(ans ?? "").trim();
  if (/^[A-Da-d]$/.test(s)) return s.toUpperCase().charCodeAt(0) - 65;
  if (/^[0-3]$/.test(s)) return Number(s);
  const idx = options.findIndex(o => String(o).trim().toLowerCase() === s.toLowerCase());
  if (idx >= 0) return idx;
  return 0;
}

function normalizeRwItem(raw, fallbackPart) {
  const part = raw.part || raw.section || raw.category || raw.type || fallbackPart || "Reading & Writing";
  const question = String(raw.question || raw.q || raw.prompt || raw.text || "").trim();
  if (!question) return null;
  const passage = raw.passage || raw.context || raw.reading || "";
  const explain = raw.explain || raw.explanation || raw.note || raw.giaiThich || "";

  let options = null;
  if (Array.isArray(raw.options) && raw.options.length > 0) {
    options = raw.options.map(x => String(x));
  } else if (Array.isArray(raw.choices) && raw.choices.length > 0) {
    options = raw.choices.map(x => String(x));
  } else if (raw.a !== undefined && raw.b !== undefined) {
    options = [raw.a, raw.b, raw.c, raw.d].filter(x => x !== undefined && x !== "").map(String);
  } else if (raw.A !== undefined && raw.B !== undefined) {
    options = [raw.A, raw.B, raw.C, raw.D].filter(x => x !== undefined && x !== "").map(String);
  }

  if (options && options.length >= 2) {
    const rawAns = raw.correct ?? raw.answer ?? raw.ans ?? raw.key ?? raw.dapAn ?? 0;
    const correctIdx = normalizeAnswerIndex(rawAns, options);
    return { part, passage, question, options, correct: correctIdx, explain };
  } else {
    // Open-ended / rewrite / rearrange typed question
    const ansText = String(raw.answer ?? raw.correct ?? raw.ans ?? raw.key ?? raw.dapAn ?? "").trim();
    return { part, passage, question, options: null, answerText: ansText, explain };
  }
}

function extractBalancedArray(src, startBracketIdx) {
  let depth = 0, inStr = null, esc = false;
  for (let i = startBracketIdx; i < src.length; i++) {
    const ch = src[i];
    if (inStr) {
      if (esc) { esc = false; continue; }
      if (ch === "\\") { esc = true; continue; }
      if (ch === inStr) inStr = null;
    } else {
      if (ch === '"' || ch === "'" || ch === "`") inStr = ch;
      else if (ch === "[") depth++;
      else if (ch === "]") {
        depth--;
        if (depth === 0) return src.slice(startBracketIdx, i + 1);
      }
    }
  }
  return null;
}

function tryParseQuestionsFromText(text) {
  const trimmed = text.trim();
  if (!trimmed) return [];

  // 1. Direct JSON parse
  try {
    const obj = JSON.parse(trimmed);
    if (Array.isArray(obj)) {
      const norm = obj.map(x => normalizeRwItem(x)).filter(Boolean);
      if (norm.length) return norm;
    }
    if (obj && typeof obj === "object") {
      let all = [];
      Object.entries(obj).forEach(([k, v]) => {
        if (Array.isArray(v)) all.push(...v.map(x => normalizeRwItem(x, k)).filter(Boolean));
      });
      if (all.length) return all;
    }
  } catch (e) {}

  // 2. Extract JS array literals from HTML / JS code (safely evaluated as data)
  const regex = /(?:const|let|var)\s+([a-zA-Z0-9_$]*(?:q|Q|question|rw|RW|reading|writing|data|de|cau)[a-zA-Z0-9_$]*)\s*=\s*\[/g;
  let m, collected = [];
  while ((m = regex.exec(text)) !== null) {
    const bracketPos = m.index + m[0].length - 1;
    const arrLiteral = extractBalancedArray(text, bracketPos);
    if (arrLiteral) {
      try {
        const val = Function('"use strict"; return (' + arrLiteral + ');')();
        if (Array.isArray(val) && val.length && typeof val[0] === "object") {
          const norm = val.map(x => normalizeRwItem(x, m[1])).filter(Boolean);
          if (norm.length > collected.length) collected = norm;
        }
      } catch (err) {}
    }
  }
  if (collected.length) return collected;

  // 3. Fallback: Pipe-separated lines "Part | Question | A | B | C | D | Answer | Explain"
  const lines = trimmed.split(/\r?\n/).map(l => l.trim()).filter(l => l && l.includes("|"));
  if (lines.length) {
    const out = [];
    for (const line of lines) {
      const p = line.split("|").map(s => s.trim());
      if (p.length >= 7) {
        const item = normalizeRwItem({
          part: p[0], question: p[1],
          options: [p[2], p[3], p[4], p[5]],
          correct: p[6], explain: p[7] || ""
        });
        if (item) out.push(item);
      } else if (p.length >= 6) {
        const item = normalizeRwItem({
          part: "Reading & Writing", question: p[0],
          options: [p[1], p[2], p[3], p[4]],
          correct: p[5]
        });
        if (item) out.push(item);
      }
    }
    if (out.length) return out;
  }
  return [];
}

function parseAndSaveRw() {
  const txt = document.getElementById("rwPasteBox").value;
  const parsed = tryParseQuestionsFromText(txt);
  const msg = document.getElementById("importMsg");
  if (!parsed.length) {
    msg.innerHTML = `<span style="color:var(--bad)">Không tách được câu hỏi. Hãy kiểm tra định dạng JSON, mảng JS (<code class="inline">const questions = [...]</code>), hoặc gửi đoạn code R&amp;W trực tiếp cho mình gộp giúp.</span>`;
    return;
  }
  localStorage.setItem(LS_RW_KEY, JSON.stringify(parsed));
  localStorage.setItem(LS_RW_META, JSON.stringify({ updatedAt: new Date().toISOString(), count: parsed.length }));
  loadRwData();
  renderRwStatus();
  msg.innerHTML = `<span style="color:var(--ok);font-weight:700">✅ Đã lưu ${parsed.length} câu Reading &amp; Writing vào trình duyệt!</span>`;
}

function resetRwToSample() {
  openModal("Quay lại bộ đề mẫu?", "Thao tác này sẽ xóa bộ đề Reading & Writing đã lưu trong trình duyệt và quay về 11 câu mẫu minh họa.", "Xóa & về đề mẫu", () => {
    localStorage.removeItem(LS_RW_KEY);
    localStorage.removeItem(LS_RW_META);
    loadRwData();
    renderRwStatus();
    document.getElementById("importMsg").textContent = "Đã khôi phục bộ đề mẫu.";
  });
}

function downloadBlob(filename, content, mime) {
  const blob = new Blob([content], { type: mime });
  const a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = filename;
  a.click();
  setTimeout(() => URL.revokeObjectURL(a.href), 1500);
}

function exportRwJson() {
  downloadBlob("tacb1-rw-questions.json", JSON.stringify(rwData, null, 2), "application/json;charset=utf-8");
}

function exportMergedHtml() {
  let doc = "<!DOCTYPE html>\n" + document.documentElement.outerHTML;
  const rx = /const DEFAULT_SAMPLE_RW = \[[\s\S]*?\];/;
  const replacement = "const DEFAULT_SAMPLE_RW = " + JSON.stringify(rwData) + ";";
  if (rx.test(doc)) {
    doc = doc.replace(rx, () => replacement);
  }
  downloadBlob("index.html", doc, "text/html;charset=utf-8");
}

/* ===================== HOME POPULATION ===================== */
function populateHome() {
  const sel = document.getElementById("mockListenSelect");
  sel.innerHTML = `<option value="random">🎲 Ngẫu nhiên 1 đề trong 12 đề (KET 5–7, Test 1–4)</option>`;
  KET_LISTENING_TESTS.forEach(t => {
    const opt = document.createElement("option");
    opt.value = t.id;
    opt.textContent = `${t.book} – ${t.test} (Part 1 & 2: 10 câu)`;
    sel.appendChild(opt);
  });

  const grid = document.getElementById("listenCardsGrid");
  grid.innerHTML = KET_LISTENING_TESTS.map(t => `
    <div class="card" style="margin:0;padding:14px">
      <div style="font-weight:700">${escapeHtml(t.book)} – ${escapeHtml(t.test)}</div>
      <div class="muted small" style="margin:4px 0 10px">Part 1 (00:00) + Part 2 (${formatTime(t.p2Start)}–${formatTime(t.p2End)}) • 10 câu</div>
      <div style="display:flex;gap:8px;flex-wrap:wrap">
        <button class="btn btn-sm btn-primary" onclick="startListenOnly('${t.id}')">🎧 Luyện ngay</button>
        <a href="${t.url}" target="_blank" rel="noopener" class="btn btn-sm">YouTube ↗</a>
      </div>
    </div>`).join("");

  document.getElementById("mockMinutes").addEventListener("input", renderRwStatus);
  renderRwStatus();
  renderHistoryAndWrongBank();
}

function switchHomeTab(name, btn) {
  document.querySelectorAll(".home-tab").forEach(el => el.classList.add("hidden"));
  document.getElementById("homeTab-" + name).classList.remove("hidden");
  document.querySelectorAll("#view-home .tabs .tab-btn").forEach(b => b.classList.remove("active"));
  if (btn) btn.classList.add("active");
  if (name === "history") renderHistoryAndWrongBank();
  if (name === "import") renderRwStatus();
}

function checkDraftBanner() {
  try {
    const raw = localStorage.getItem(LS_DRAFT);
    if (raw) {
      const d = JSON.parse(raw);
      if (d && d.mode && (d.listenTest || (d.rwItems && d.rwItems.length))) {
        document.getElementById("resumeBanner").classList.remove("hidden");
        return;
      }
    }
  } catch (e) {}
  document.getElementById("resumeBanner").classList.add("hidden");
}

function discardSavedExam() {
  localStorage.removeItem(LS_DRAFT);
  document.getElementById("resumeBanner").classList.add("hidden");
}

function resumeSavedExam() {
  try {
    const d = JSON.parse(localStorage.getItem(LS_DRAFT));
    if (!d) return;
    exam = d;
    openExamView();
  } catch (e) {
    discardSavedExam();
  }
}

/* ===================== EXAM START ===================== */
function prepareRwItems(sourceList, shuffleQ, shuffleOpts, limit) {
  let list = sourceList.map((q, idx) => {
    const copy = JSON.parse(JSON.stringify(q));
    copy._uid = "rw_" + idx + "_" + Math.random().toString(36).slice(2, 6);
    if (Array.isArray(copy.options) && shuffleOpts) {
      const correctStr = copy.options[copy.correct];
      const sh = shuffleArr(copy.options);
      copy.options = sh;
      copy.correct = sh.indexOf(correctStr);
    }
    return copy;
  });
  if (shuffleQ) list = shuffleArr(list);
  if (limit && limit > 0 && limit < list.length) list = list.slice(0, limit);
  return list;
}

function startMockExam() {
  const chosenId = document.getElementById("mockListenSelect").value;
  const listenTest = chosenId === "random"
    ? KET_LISTENING_TESTS[Math.floor(Math.random() * KET_LISTENING_TESTS.length)]
    : KET_LISTENING_TESTS.find(t => t.id === chosenId) || KET_LISTENING_TESTS[0];

  const mins = Math.max(5, Math.min(180, Number(document.getElementById("mockMinutes").value) || 60));
  const limit = Math.max(0, Number(document.getElementById("mockRwLimit").value) || 0);
  const shuffleQ = document.getElementById("optShuffleRw").checked;
  const shuffleOpts = document.getElementById("optShuffleOpts").checked;
  const lockListen = document.getElementById("optLockListen").checked;

  exam = {
    mode: "mock",
    title: `Thi thử 60 phút (${listenTest.book} ${listenTest.test} P1&2 + R&W)`,
    totalSeconds: mins * 60,
    remainingSeconds: mins * 60,
    startedAt: Date.now(),
    stage: "listen", // "listen" | "rw"
    lockListen,
    listenLocked: false,
    listenTest: JSON.parse(JSON.stringify(listenTest)),
    listenP1Ans: {}, // qNum -> option text
    listenP2Ans: {}, // qNum -> option text
    listenFlags: {}, // key -> true
    rwItems: prepareRwItems(rwData, shuffleQ, shuffleOpts, limit),
    rwAns: {},       // uid -> number | string
    rwFlags: {},     // uid -> true
    rwPartFilter: "ALL",
    rwViewMode: "all",
    rwSingleIdx: 0,
    isSampleRw: !customRwData
  };
  saveDraft();
  openExamView();
}

function startSameMockAgain() {
  goHome();
  document.getElementById("mockListenSelect").value = "random";
  startMockExam();
}

function startListenOnly(testId) {
  const listenTest = KET_LISTENING_TESTS.find(t => t.id === testId) || KET_LISTENING_TESTS[0];
  exam = {
    mode: "listen",
    title: `Luyện Nghe – ${listenTest.book} ${listenTest.test} (Part 1 & 2)`,
    totalSeconds: 0,
    remainingSeconds: 0,
    startedAt: Date.now(),
    stage: "listen",
    lockListen: false,
    listenLocked: false,
    listenTest: JSON.parse(JSON.stringify(listenTest)),
    listenP1Ans: {},
    listenP2Ans: {},
    listenFlags: {},
    rwItems: [],
    rwAns: {},
    rwFlags: {},
    rwPartFilter: "ALL",
    rwViewMode: "all",
    rwSingleIdx: 0,
    isSampleRw: false
  };
  saveDraft();
  openExamView();
}

function startRwPractice(partName) {
  const filtered = partName === "ALL" ? rwData : rwData.filter(q => (q.part || "Reading & Writing") === partName);
  if (!filtered.length) return;
  exam = {
    mode: "rw",
    title: `Luyện R&W – ${partName === "ALL" ? "Tất cả" : partName}`,
    totalSeconds: 0,
    remainingSeconds: 0,
    startedAt: Date.now(),
    stage: "rw",
    lockListen: false,
    listenLocked: true,
    listenTest: null,
    listenP1Ans: {},
    listenP2Ans: {},
    listenFlags: {},
    rwItems: prepareRwItems(filtered, false, false, 0),
    rwAns: {},
    rwFlags: {},
    rwPartFilter: "ALL",
    rwViewMode: "all",
    rwSingleIdx: 0,
    isSampleRw: !customRwData
  };
  saveDraft();
  openExamView();
}

function startWrongBankPractice() {
  const bank = getWrongBank();
  if (!bank.length) return;
  const rwOnly = bank.map(item => ({
    part: item.part || "Ôn câu sai",
    passage: item.passage || "",
    question: item.question,
    options: item.options || null,
    correct: item.correctIndex ?? 0,
    answerText: item.answerText || item.correctLabel || "",
    explain: item.explain || item.script || ""
  }));
  exam = {
    mode: "wrong",
    title: `Ôn tập lại câu sai (${rwOnly.length} câu)`,
    totalSeconds: 0,
    remainingSeconds: 0,
    startedAt: Date.now(),
    stage: "rw",
    lockListen: false,
    listenLocked: true,
    listenTest: null,
    listenP1Ans: {},
    listenP2Ans: {},
    listenFlags: {},
    rwItems: prepareRwItems(rwOnly, false, false, 0),
    rwAns: {},
    rwFlags: {},
    rwPartFilter: "ALL",
    rwViewMode: "all",
    rwSingleIdx: 0,
    isSampleRw: false
  };
  saveDraft();
  openExamView();
}

/* ===================== EXAM RENDERING & STAGE SWITCH ===================== */
function saveDraft() {
  if (exam) localStorage.setItem(LS_DRAFT, JSON.stringify(exam));
}

function showView(id) {
  ["view-home", "view-exam", "view-result"].forEach(v => document.getElementById(v).classList.add("hidden"));
  document.getElementById(id).classList.remove("hidden");
  window.scrollTo({ top: 0, behavior: "instant" });
}

function openExamView() {
  showView("view-exam");
  document.getElementById("stagePill").classList.remove("hidden");

  // Timer setup
  clearInterval(timerInterval);
  const tPill = document.getElementById("timerPill");
  if (exam.totalSeconds > 0) {
    tPill.classList.remove("hidden");
    updateTimerDisplay();
    timerInterval = setInterval(() => {
      exam.remainingSeconds--;
      updateTimerDisplay();
      if (exam.remainingSeconds % 5 === 0) saveDraft();
      if (exam.remainingSeconds <= 0) {
        clearInterval(timerInterval);
        submitExam(true);
      }
    }, 1000);
  } else {
    tPill.classList.add("hidden");
  }

  // Render listening if present
  if (exam.listenTest) {
    document.getElementById("paletteListenBlock").classList.remove("hidden");
    renderListeningSection();
    if (exam.stage === "listen" && ytApiReady) {
      mountYtPlayer(exam.listenTest);
    }
  } else {
    document.getElementById("paletteListenBlock").classList.add("hidden");
    destroyYtPlayer();
  }

  // Render R&W if present
  if (exam.rwItems.length) {
    document.getElementById("paletteRwBlock").classList.remove("hidden");
    renderRwSection();
  } else {
    document.getElementById("paletteRwBlock").classList.add("hidden");
  }

  applyStageVisibility();
  renderPalette();
}

function updateTimerDisplay() {
  const pill = document.getElementById("timerPill");
  pill.textContent = "⏱ " + formatTime(exam.remainingSeconds);
  if (exam.remainingSeconds <= 300) pill.classList.add("danger");
  else pill.classList.remove("danger");
}

function applyStageVisibility() {
  const isListen = exam.stage === "listen";
  document.getElementById("listeningArea").classList.toggle("hidden", !isListen);
  document.getElementById("rwArea").classList.toggle("hidden", isListen);

  const stagePill = document.getElementById("stagePill");
  const titleEl = document.getElementById("examStageTitle");
  const subEl = document.getElementById("examStageSubtitle");
  const btnArea = document.getElementById("examStageBtns");
  const sideSwitch = document.getElementById("sideSwitchBtn");

  if (exam.mode === "mock") {
    if (isListen) {
      stagePill.textContent = "Phần 1/2: Listening";
      titleEl.textContent = "Phần 1/2: Listening (CHỈ Part 1 & Part 2)";
      subEl.textContent = `${exam.listenTest.title} • Sau khi xong bấm chuyển sang Reading & Writing.`;
      btnArea.innerHTML = `<button class="btn btn-sm btn-primary" onclick="confirmGoToRw()">Sang R&amp;W ➔</button>`;
      document.getElementById("listenToRwFooter").classList.remove("hidden");
      sideSwitch.classList.remove("hidden");
    } else {
      stagePill.textContent = "Phần 2/2: Reading & Writing";
      titleEl.textContent = `Phần 2/2: Reading & Writing (${exam.rwItems.length} câu)`;
      subEl.textContent = exam.listenLocked
        ? "Phần Nghe đã khóa (chế độ thi thật). Hoàn thành xong bấm Nộp bài."
        : "Bạn vẫn có thể quay lại xem phần Nghe nếu muốn.";
      btnArea.innerHTML = exam.listenLocked
        ? `<button class="btn btn-sm btn-ok" onclick="confirmSubmitExam()">Nộp bài</button>`
        : `<button class="btn btn-sm" onclick="switchToListenStage()">← Quay lại Nghe</button>
           <button class="btn btn-sm btn-ok" onclick="confirmSubmitExam()">Nộp bài</button>`;
      sideSwitch.classList.add("hidden");
      destroyYtPlayer();
    }
  } else if (exam.mode === "listen") {
    stagePill.textContent = "Luyện Nghe P1 & P2";
    titleEl.textContent = exam.title;
    subEl.textContent = "Part 1 (5 câu) + Part 2 (5 câu) • Video tự dừng trước Part 3.";
    btnArea.innerHTML = `<button class="btn btn-sm btn-ok" onclick="confirmSubmitExam()">Chấm bài ngay</button>`;
    document.getElementById("listenToRwFooter").innerHTML = `
      <div><h3 class="mb-0">Đã làm xong Part 1 &amp; Part 2?</h3><div class="muted small">Nộp bài để xem đáp án và trích đoạn script.</div></div>
      <button class="btn btn-ok btn-lg" onclick="confirmSubmitExam()">✅ Nộp &amp; Chấm điểm</button>`;
    sideSwitch.classList.add("hidden");
  } else {
    stagePill.textContent = exam.mode === "wrong" ? "Ôn câu sai" : "Luyện R&W";
    titleEl.textContent = exam.title;
    subEl.textContent = `${exam.rwItems.length} câu hỏi`;
    btnArea.innerHTML = `<button class="btn btn-sm btn-ok" onclick="confirmSubmitExam()">Chấm bài</button>`;
    sideSwitch.classList.add("hidden");
  }
}

function confirmGoToRw() {
  if (exam.mode !== "mock") return;
  const unans = countListenUnanswered();
  const lockMsg = exam.lockListen
    ? "Phần Listening sẽ <strong>bị khóa</strong> và bạn không thể quay lại sửa đáp án nghe nữa."
    : "Bạn vẫn có thể quay lại phần Listening nếu cần.";
  const body = (unans > 0
    ? `Bạn còn <strong>${unans}/10 câu Listening chưa chọn đáp án</strong>. `
    : `Bạn đã trả lời đủ <strong>10/10 câu Listening</strong>! `) + lockMsg;
  openModal("Chuyển sang Phần 2: Reading & Writing?", body, "Chuyển sang R&W ➔", () => {
    if (exam.lockListen) exam.listenLocked = true;
    exam.stage = "rw";
    saveDraft();
    applyStageVisibility();
    renderPalette();
    window.scrollTo({ top: 0, behavior: "smooth" });
  });
}

function switchToListenStage() {
  if (exam.listenLocked) return;
  exam.stage = "listen";
  saveDraft();
  applyStageVisibility();
  renderPalette();
  if (ytApiReady && exam.listenTest) mountYtPlayer(exam.listenTest);
  window.scrollTo({ top: 0, behavior: "smooth" });
}

/* ===================== YOUTUBE PLAYER (PART 1 & 2 CLIPPED) ===================== */
function destroyYtPlayer() {
  clearInterval(ytStopMonitor);
  ytStopMonitor = null;
  if (ytPlayer && typeof ytPlayer.destroy === "function") {
    try { ytPlayer.destroy(); } catch (e) {}
  }
  ytPlayer = null;
}

function mountYtPlayer(test) {
  destroyYtPlayer();
  const mountParent = document.querySelector(".video-wrap");
  mountParent.innerHTML = `<div id="ytPlayerMount"></div>`;
  try {
    ytPlayer = new YT.Player("ytPlayerMount", {
      videoId: test.videoId,
      playerVars: {
        start: test.p1Start,
        end: test.p2End,
        rel: 0,
        modestbranding: 1,
        playsinline: 1
      },
      events: {
        onReady: () => {
          const rate = Number(document.getElementById("ytSpeedSel").value) || 1;
          try { ytPlayer.setPlaybackRate(rate); } catch (e) {}
        },
        onStateChange: (ev) => {
          if (ev.data === YT.PlayerState.PLAYING) {
            clearInterval(ytStopMonitor);
            ytStopMonitor = setInterval(() => {
              if (!ytPlayer || typeof ytPlayer.getCurrentTime !== "function") return;
              if (ytPlayer.getCurrentTime() >= test.p2End) {
                ytPlayer.pauseVideo();
                clearInterval(ytStopMonitor);
              }
            }, 500);
          } else {
            clearInterval(ytStopMonitor);
          }
        }
      }
    });
  } catch (e) {
    mountParent.innerHTML = `<iframe src="https://www.youtube.com/embed/${test.videoId}?start=${test.p1Start}&end=${test.p2End}&rel=0" allow="autoplay; encrypted-media" allowfullscreen></iframe>`;
  }
}

function seekAndPlay(which) {
  if (!exam || !exam.listenTest) return;
  const sec = which === "p2" ? exam.listenTest.p2Start : exam.listenTest.p1Start;
  if (ytPlayer && typeof ytPlayer.seekTo === "function") {
    ytPlayer.seekTo(sec, true);
    ytPlayer.playVideo();
  }
}

function seekRelative(delta) {
  if (ytPlayer && typeof ytPlayer.getCurrentTime === "function") {
    const t = Math.max(0, Math.min(exam.listenTest.p2End - 1, ytPlayer.getCurrentTime() + delta));
    ytPlayer.seekTo(t, true);
  }
}

function togglePlayPause() {
  if (!ytPlayer || typeof ytPlayer.getPlayerState !== "function") return;
  if (ytPlayer.getPlayerState() === YT.PlayerState.PLAYING) ytPlayer.pauseVideo();
  else ytPlayer.playVideo();
}

function setPlaybackRate(val) {
  if (ytPlayer && typeof ytPlayer.setPlaybackRate === "function") {
    ytPlayer.setPlaybackRate(Number(val) || 1);
  }
}

/* ===================== RENDER LISTENING ===================== */
function renderListeningSection() {
  const t = exam.listenTest;
  document.getElementById("ytExternalLink").href = t.url;
  document.getElementById("btnJumpP2").textContent = `⏭ Part 2 (${formatTime(t.p2Start)})`;

  // Part 1
  const p1El = document.getElementById("listenPart1Container");
  p1El.innerHTML = t.part1.map(q => {
    const fkey = "p1_" + q.qNum;
    const isFlag = !!exam.listenFlags[fkey];
    const chosen = exam.listenP1Ans[q.qNum];
    return `
      <div class="q-card ${isFlag ? "flagged" : ""}" id="card_${fkey}">
        <div class="q-head">
          <div><span class="q-num">Câu ${q.qNum}</span><span class="q-part-tag">Listening Part 1</span></div>
          <button class="flag-btn ${isFlag ? "active" : ""}" onclick="toggleListenFlag('${fkey}')">${isFlag ? "🚩 Đã gắn cờ" : "🏳 Đánh dấu"}</button>
        </div>
        <div class="q-text">${escapeHtml(q.question)}</div>
        <div class="opt-list">
          ${q.options.map((opt, idx) => {
            const sel = chosen === opt;
            const letter = String.fromCharCode(65 + idx);
            return `<div class="opt-item ${sel ? "selected" : ""}" onclick="selectListenP1(${q.qNum}, ${JSON.stringify(opt).replace(/"/g, '&quot;')})">
              <span class="opt-letter">${letter}</span>
              <span>${escapeHtml(opt)}</span>
            </div>`;
          }).join("")}
        </div>
      </div>`;
  }).join("");

  // Part 2
  document.getElementById("listenPart2Inst").textContent = t.part2.instruction;
  renderPart2BankAndRows();
}

function renderPart2BankAndRows() {
  const p2 = exam.listenTest.part2;
  const usedSet = new Set([p2.example.match]);
  p2.items.forEach(it => { if (exam.listenP2Ans[it.qNum]) usedSet.add(exam.listenP2Ans[it.qNum]); });

  document.getElementById("listenPart2Bank").innerHTML = p2.options.map(opt =>
    `<span class="p2-chip ${usedSet.has(opt) ? "used" : ""}">${escapeHtml(opt)}</span>`
  ).join("");

  const container = document.getElementById("listenPart2Container");
  let html = `
    <div class="p2-row example-row">
      <div><strong>Ví dụ (0):</strong> ${escapeHtml(p2.example.item)}</div>
      <div style="font-weight:600;color:var(--ok)">→ ${escapeHtml(p2.example.match)}</div>
      <div class="muted small">Mẫu</div>
    </div>`;

  html += p2.items.map(it => {
    const fkey = "p2_" + it.qNum;
    const isFlag = !!exam.listenFlags[fkey];
    const chosen = exam.listenP2Ans[it.qNum] || "";
    const optsHtml = `<option value="">— Chọn ${escapeHtml(p2.rightLabel)} —</option>` +
      p2.options.map(o => `<option value="${escapeHtml(o)}" ${chosen === o ? "selected" : ""}>${escapeHtml(o)}</option>`).join("");
    return `
      <div class="p2-row ${isFlag ? "flagged" : ""}" id="card_${fkey}" style="${isFlag ? "border-color:var(--warn)" : ""}">
        <div><span class="q-num" style="margin-right:6px">Câu ${it.qNum}</span><strong>${escapeHtml(it.item)}</strong></div>
        <select onchange="selectListenP2(${it.qNum}, this.value)" style="padding:8px 10px;border-radius:8px;border:1px solid var(--border);background:var(--surface);color:var(--text)">
          ${optsHtml}
        </select>
        <button class="flag-btn ${isFlag ? "active" : ""}" onclick="toggleListenFlag('${fkey}')">${isFlag ? "🚩" : "🏳"}</button>
      </div>`;
  }).join("");
  container.innerHTML = html;
}

function selectListenP1(qNum, optText) {
  exam.listenP1Ans[qNum] = optText;
  saveDraft();
  renderListeningSection();
  renderPalette();
}

function selectListenP2(qNum, val) {
  if (val) exam.listenP2Ans[qNum] = val;
  else delete exam.listenP2Ans[qNum];
  saveDraft();
  renderPart2BankAndRows();
  renderPalette();
}

function toggleListenFlag(fkey) {
  if (exam.listenFlags[fkey]) delete exam.listenFlags[fkey];
  else exam.listenFlags[fkey] = true;
  saveDraft();
  renderListeningSection();
  renderPalette();
}

/* ===================== RENDER READING & WRITING ===================== */
function renderRwSection() {
  const parts = ["ALL"];
  exam.rwItems.forEach(q => {
    const p = q.part || "Reading & Writing";
    if (!parts.includes(p)) parts.push(p);
  });

  document.getElementById("rwPartTabs").innerHTML = parts.map(p => {
    const label = p === "ALL" ? `Tất cả (${exam.rwItems.length})` : p;
    return `<button class="tab-btn ${exam.rwPartFilter === p ? "active" : ""}" onclick="setRwPartFilter(${JSON.stringify(p).replace(/"/g, '&quot;')})">${escapeHtml(label)}</button>`;
  }).join("");

  document.getElementById("rwViewModeSel").value = exam.rwViewMode;
  renderRwQuestions();
}

function setRwPartFilter(part) {
  exam.rwPartFilter = part;
  exam.rwSingleIdx = 0;
  saveDraft();
  renderRwSection();
}

function changeRwViewMode(mode) {
  exam.rwViewMode = mode;
  exam.rwSingleIdx = 0;
  saveDraft();
  renderRwQuestions();
}

function getFilteredRw() {
  if (exam.rwPartFilter === "ALL") return exam.rwItems.map((item, globalIdx) => ({ item, globalIdx }));
  return exam.rwItems
    .map((item, globalIdx) => ({ item, globalIdx }))
    .filter(x => (x.item.part || "Reading & Writing") === exam.rwPartFilter);
}

function renderRwQuestions() {
  const list = getFilteredRw();
  const container = document.getElementById("rwQuestionsContainer");
  const nav = document.getElementById("rwSingleNav");
  if (!list.length) {
    container.innerHTML = `<div class="card muted">Không có câu hỏi nào ở mục này.</div>`;
    nav.classList.add("hidden");
    return;
  }

  let toShow = list;
  if (exam.rwViewMode === "single") {
    exam.rwSingleIdx = Math.max(0, Math.min(list.length - 1, exam.rwSingleIdx));
    toShow = [list[exam.rwSingleIdx]];
    nav.classList.remove("hidden");
    document.getElementById("rwSingleCounter").textContent = `Câu ${exam.rwSingleIdx + 1} / ${list.length}`;
    document.getElementById("btnPrevRw").disabled = exam.rwSingleIdx === 0;
    document.getElementById("btnNextRw").disabled = exam.rwSingleIdx === list.length - 1;
  } else {
    nav.classList.add("hidden");
  }

  const baseNum = exam.listenTest ? 10 : 0;
  let lastPassage = null;
  container.innerHTML = toShow.map(({ item, globalIdx }) => {
    const num = baseNum + globalIdx + 1;
    const isFlag = !!exam.rwFlags[item._uid];
    const ans = exam.rwAns[item._uid];
    const showPassage = item.passage && (exam.rwViewMode === "single" || item.passage !== lastPassage);
    if (item.passage) lastPassage = item.passage;

    let bodyHtml = "";
    if (Array.isArray(item.options) && item.options.length > 0) {
      bodyHtml = `<div class="opt-list">
        ${item.options.map((opt, oi) => {
          const letter = String.fromCharCode(65 + oi);
          const sel = ans === oi;
          return `<div class="opt-item ${sel ? "selected" : ""}" onclick="selectRwMcq('${item._uid}', ${oi})">
            <span class="opt-letter">${letter}</span>
            <span>${escapeHtml(opt)}</span>
          </div>`;
        }).join("")}
      </div>`;
    } else {
      bodyHtml = `<input type="text" value="${escapeHtml(ans ?? "")}" placeholder="Nhập câu trả lời của bạn..."
        oninput="setRwText('${item._uid}', this.value)"
        style="width:100%;padding:10px 12px;border-radius:10px;border:1.5px solid var(--border);background:var(--surface);color:var(--text)">`;
    }

    return `
      <div class="q-card ${isFlag ? "flagged" : ""}" id="card_${item._uid}">
        <div class="q-head">
          <div><span class="q-num">Câu ${num}</span><span class="q-part-tag">${escapeHtml(item.part || "Reading & Writing")}</span></div>
          <button class="flag-btn ${isFlag ? "active" : ""}" onclick="toggleRwFlag('${item._uid}')">${isFlag ? "🚩 Đã gắn cờ" : "🏳 Đánh dấu"}</button>
        </div>
        ${showPassage ? `<div class="passage-box">${escapeHtml(item.passage)}</div>` : ""}
        <div class="q-text">${escapeHtml(item.question)}</div>
        ${bodyHtml}
      </div>`;
  }).join("");
}

function selectRwMcq(uid, optIdx) {
  exam.rwAns[uid] = optIdx;
  saveDraft();
  renderRwQuestions();
  renderPalette();
}

function setRwText(uid, val) {
  if (val.trim()) exam.rwAns[uid] = val;
  else delete exam.rwAns[uid];
  saveDraft();
  renderPalette();
}

function toggleRwFlag(uid) {
  if (exam.rwFlags[uid]) delete exam.rwFlags[uid];
  else exam.rwFlags[uid] = true;
  saveDraft();
  renderRwQuestions();
  renderPalette();
}

function moveRwSingle(delta) {
  exam.rwSingleIdx += delta;
  saveDraft();
  renderRwQuestions();
}

/* ===================== QUESTION PALETTE ===================== */
function countListenUnanswered() {
  if (!exam || !exam.listenTest) return 0;
  let c = 0;
  for (let i = 1; i <= 5; i++) if (!exam.listenP1Ans[i]) c++;
  for (let i = 6; i <= 10; i++) if (!exam.listenP2Ans[i]) c++;
  return c;
}

function renderPalette() {
  let total = 0, answered = 0;
  if (exam.listenTest) {
    total += 10;
    const lg = document.getElementById("paletteListenGrid");
    let html = "";
    for (let i = 1; i <= 5; i++) {
      const a = !!exam.listenP1Ans[i]; if (a) answered++;
      const f = !!exam.listenFlags["p1_" + i];
      html += `<button class="pal-btn ${a ? "answered" : ""} ${f ? "flagged" : ""}" onclick="jumpToListenQ('p1_${i}')">${i}</button>`;
    }
    for (let i = 6; i <= 10; i++) {
      const a = !!exam.listenP2Ans[i]; if (a) answered++;
      const f = !!exam.listenFlags["p2_" + i];
      html += `<button class="pal-btn ${a ? "answered" : ""} ${f ? "flagged" : ""}" onclick="jumpToListenQ('p2_${i}')">${i}</button>`;
    }
    lg.innerHTML = html;
  }

  if (exam.rwItems.length) {
    total += exam.rwItems.length;
    const baseNum = exam.listenTest ? 10 : 0;
    document.getElementById("paletteRwGrid").innerHTML = exam.rwItems.map((it, idx) => {
      const a = exam.rwAns[it._uid] !== undefined && exam.rwAns[it._uid] !== "";
      if (a) answered++;
      const f = !!exam.rwFlags[it._uid];
      return `<button class="pal-btn ${a ? "answered" : ""} ${f ? "flagged" : ""}" onclick="jumpToRwQ(${idx})">${baseNum + idx + 1}</button>`;
    }).join("");
  }

  document.getElementById("answeredCounter").textContent = `${answered}/${total} đã làm`;
  document.getElementById("progressFill").style.width = total ? Math.round((answered / total) * 100) + "%" : "0%";
}

function jumpToListenQ(fkey) {
  if (exam.stage !== "listen") {
    if (exam.listenLocked) return;
    switchToListenStage();
  }
  setTimeout(() => document.getElementById("card_" + fkey)?.scrollIntoView({ behavior: "smooth", block: "center" }), 60);
}

function jumpToRwQ(globalIdx) {
  if (exam.stage !== "rw") {
    confirmGoToRw();
    return;
  }
  exam.rwPartFilter = "ALL";
  if (exam.rwViewMode === "single") exam.rwSingleIdx = globalIdx;
  renderRwSection();
  const uid = exam.rwItems[globalIdx]._uid;
  setTimeout(() => document.getElementById("card_" + uid)?.scrollIntoView({ behavior: "smooth", block: "center" }), 60);
}

/* ===================== SUBMIT & GRADING ===================== */
function confirmSubmitExam() {
  const listenUnans = countListenUnanswered();
  const rwUnans = exam.rwItems.filter(it => exam.rwAns[it._uid] === undefined || exam.rwAns[it._uid] === "").length;
  const totalUnans = listenUnans + rwUnans;
  const msg = totalUnans > 0
    ? `Bạn còn <strong>${totalUnans} câu chưa trả lời</strong> (Nghe: ${listenUnans}, R&amp;W: ${rwUnans}). Chắc chắn nộp bài chứ?`
    : "Bạn đã hoàn thành toàn bộ câu hỏi! Nộp bài để xem điểm ngay?";
  openModal("Xác nhận nộp bài", msg, "Nộp bài ngay", () => submitExam(false));
}

function normStr(s) {
  return String(s ?? "").toLowerCase().replace(/[.,!?;:"'()]/g, "").replace(/\s+/g, " ").trim();
}

function submitExam(isTimeout) {
  clearInterval(timerInterval);
  destroyYtPlayer();
  const elapsedSec = Math.round((Date.now() - exam.startedAt) / 1000);
  const details = [];
  const sectionStats = {};

  function addStat(key, isCorrect) {
    if (!sectionStats[key]) sectionStats[key] = { correct: 0, total: 0 };
    sectionStats[key].total++;
    if (isCorrect) sectionStats[key].correct++;
  }

  // Grade Listening
  if (exam.listenTest) {
    const t = exam.listenTest;
    t.part1.forEach(q => {
      const userAns = exam.listenP1Ans[q.qNum] || "";
      const isBlank = !userAns;
      const isCorrect = userAns === q.correct;
      addStat("Listening Part 1", isCorrect);
      details.push({
        num: q.qNum, section: "Listening Part 1", part: `${t.book} ${t.test} – Part 1`,
        question: q.question, passage: "", options: q.options,
        userLabel: userAns || "(Bỏ trống)", correctLabel: q.correct,
        correctIndex: q.options.indexOf(q.correct),
        isCorrect, isBlank, flagged: !!exam.listenFlags["p1_" + q.qNum],
        explain: q.script, script: q.script, isListening: true
      });
    });
    t.part2.items.forEach(it => {
      const userAns = exam.listenP2Ans[it.qNum] || "";
      const isBlank = !userAns;
      const isCorrect = userAns === it.correct;
      addStat("Listening Part 2", isCorrect);
      details.push({
        num: it.qNum, section: "Listening Part 2", part: `${t.book} ${t.test} – Part 2`,
        question: `${t.part2.leftLabel}: ${it.item} (${t.part2.rightLabel}?)`,
        passage: "", options: t.part2.options,
        userLabel: userAns || "(Bỏ trống)", correctLabel: it.correct,
        correctIndex: t.part2.options.indexOf(it.correct),
        isCorrect, isBlank, flagged: !!exam.listenFlags["p2_" + it.qNum],
        explain: it.script, script: it.script, isListening: true
      });
    });
  }

  // Grade R&W
  const baseNum = exam.listenTest ? 10 : 0;
  exam.rwItems.forEach((it, idx) => {
    const raw = exam.rwAns[it._uid];
    const partName = it.part || "Reading & Writing";
    let isBlank = raw === undefined || raw === "";
    let isCorrect = false, userLabel = "(Bỏ trống)", correctLabel = "";

    if (Array.isArray(it.options) && it.options.length > 0) {
      correctLabel = `${String.fromCharCode(65 + it.correct)}. ${it.options[it.correct]}`;
      if (!isBlank) {
        userLabel = `${String.fromCharCode(65 + raw)}. ${it.options[raw]}`;
        isCorrect = raw === it.correct;
      }
    } else {
      correctLabel = it.answerText || "";
      if (!isBlank) {
        userLabel = String(raw);
        isCorrect = normStr(raw) === normStr(correctLabel);
      }
    }

    addStat(partName, isCorrect);
    details.push({
      num: baseNum + idx + 1, section: partName, part: partName,
      question: it.question, passage: it.passage || "", options: it.options,
      userLabel, correctLabel, correctIndex: it.correct, answerText: it.answerText || "",
      isCorrect, isBlank, flagged: !!exam.rwFlags[it._uid],
      explain: it.explain || "", isListening: false
    });
  });

  const total = details.length;
  const correct = details.filter(d => d.isCorrect).length;
  const pct = total ? Math.round((correct / total) * 100) : 0;
  const scale10 = total ? ((correct / total) * 10).toFixed(2) : "0.00";

  lastResult = {
    title: exam.title, mode: exam.mode, isTimeout,
    date: new Date().toLocaleString("vi-VN"),
    elapsedSec, total, correct, pct, scale10,
    sectionStats, details,
    listenTest: exam.listenTest
  };

  // Persist history & wrong bank
  saveHistoryRecord(lastResult);
  updateWrongBank(details);
  localStorage.removeItem(LS_DRAFT);
  document.getElementById("resumeBanner").classList.add("hidden");

  renderResultView("all");
  showView("view-result");
  document.getElementById("stagePill").classList.add("hidden");
  document.getElementById("timerPill").classList.add("hidden");
  document.getElementById("progressFill").style.width = "100%";
}

function renderResultView(filterMode) {
  const r = lastResult;
  document.getElementById("resScale10").textContent = r.scale10;
  document.getElementById("resHeadline").textContent = r.isTimeout
    ? `⏰ Hết giờ – Đã tự động nộp bài`
    : (Number(r.scale10) >= 8 ? "🎉 Rất tốt! Giữ phong độ nhé!" : Number(r.scale10) >= 5 ? "👍 Đạt yêu cầu – Ôn thêm câu sai là ổn!" : "💪 Cần ôn kỹ lại các câu sai bên dưới");

  document.getElementById("resSubline").textContent =
    `${r.title} • Đúng ${r.correct}/${r.total} câu (${r.pct}%) • Thời gian: ${formatTime(r.elapsedSec)} • ${r.date}`;

  document.getElementById("resBars").innerHTML = Object.entries(r.sectionStats).map(([k, v]) => {
    const p = v.total ? Math.round((v.correct / v.total) * 100) : 0;
    const color = p >= 80 ? "var(--ok)" : p >= 50 ? "var(--primary)" : "var(--bad)";
    return `<div class="stat-bar-row">
      <div class="stat-bar-label"><span>${escapeHtml(k)}</span><span>${v.correct}/${v.total} (${p}%)</span></div>
      <div class="stat-bar-bg"><div class="stat-bar-fill" style="width:${p}%;background:${color}"></div></div>
    </div>`;
  }).join("");

  const wrongCount = r.details.filter(d => !d.isCorrect).length;
  document.getElementById("btnRetryWrongRes").disabled = wrongCount === 0;
  document.getElementById("btnRetryWrongRes").textContent = wrongCount ? `🔁 Làm lại ${wrongCount} câu sai` : "Không có câu sai!";

  const vWrap = document.getElementById("resAnsVideoBtnWrap");
  if (r.listenTest) {
    vWrap.innerHTML = `<a class="btn btn-sm btn-primary" href="${r.listenTest.url}&t=${r.listenTest.ansStart}s" target="_blank" rel="noopener">🎬 Xem Answer + Scripts gốc (${formatTime(r.listenTest.ansStart)}) ↗</a>`;
  } else {
    vWrap.innerHTML = "";
  }

  renderResultDetails(filterMode);
}

function filterResults(mode, btn) {
  document.querySelectorAll("#resultFilterTabs .tab-btn").forEach(b => b.classList.remove("active"));
  if (btn) btn.classList.add("active");
  renderResultDetails(mode);
}

function renderResultDetails(mode) {
  let list = lastResult.details;
  if (mode === "wrong") list = list.filter(d => !d.isCorrect && !d.isBlank);
  else if (mode === "correct") list = list.filter(d => d.isCorrect);
  else if (mode === "blank") list = list.filter(d => d.isBlank);
  else if (mode === "flagged") list = list.filter(d => d.flagged);

  const el = document.getElementById("resultDetailList");
  if (!list.length) {
    el.innerHTML = `<div class="muted" style="padding:12px 0">Không có câu hỏi nào trong bộ lọc này.</div>`;
    return;
  }
  el.innerHTML = list.map(d => `
    <div class="q-card ${d.isCorrect ? "correct-card" : "wrong-card"}">
      <div class="q-head">
        <div>
          <span class="q-num">Câu ${d.num}</span>
          <span class="q-part-tag">${escapeHtml(d.part)}</span>
          ${d.flagged ? `<span class="q-part-tag" style="color:var(--warn)">🚩 Đánh dấu</span>` : ""}
        </div>
        <strong style="color:${d.isCorrect ? "var(--ok)" : "var(--bad)"}">${d.isCorrect ? "✔ Đúng" : d.isBlank ? "○ Bỏ trống" : "✘ Sai"}</strong>
      </div>
      ${d.passage ? `<div class="passage-box">${escapeHtml(d.passage)}</div>` : ""}
      <div class="q-text">${escapeHtml(d.question)}</div>
      <div style="font-size:14px">
        <div><strong>Bạn chọn:</strong> <span style="color:${d.isCorrect ? "var(--ok)" : "var(--bad)"}">${escapeHtml(d.userLabel)}</span></div>
        ${d.isCorrect ? "" : `<div><strong>Đáp án đúng:</strong> <span style="color:var(--ok);font-weight:700">${escapeHtml(d.correctLabel)}</span></div>`}
      </div>
      ${d.explain ? `<div class="explain-box"><strong>${d.isListening ? "Trích đoạn Transcript:" : "Giải thích:"}</strong> ${escapeHtml(d.explain)}</div>` : ""}
    </div>`).join("");
}

function retryWrongFromResult() {
  const wrong = lastResult.details.filter(d => !d.isCorrect);
  if (!wrong.length) return;
  const items = wrong.map(d => ({
    part: d.part, passage: d.passage || "",
    question: d.question, options: d.options || null,
    correct: d.options ? Math.max(0, d.options.indexOf(d.isListening ? d.correctLabel : d.options[d.correctIndex])) : 0,
    answerText: d.correctLabel, explain: d.explain || ""
  }));
  exam = {
    mode: "wrong", title: `Làm lại ${items.length} câu sai`,
    totalSeconds: 0, remainingSeconds: 0, startedAt: Date.now(),
    stage: "rw", lockListen: false, listenLocked: true, listenTest: null,
    listenP1Ans: {}, listenP2Ans: {}, listenFlags: {},
    rwItems: prepareRwItems(items, false, false, 0),
    rwAns: {}, rwFlags: {}, rwPartFilter: "ALL", rwViewMode: "all", rwSingleIdx: 0, isSampleRw: false
  };
  saveDraft();
  openExamView();
}

function exportResultTxt() {
  if (!lastResult) return;
  const r = lastResult;
  const lines = [
    `KẾT QUẢ BÀI THI TACB1 - ${r.title}`,
    `Ngày: ${r.date} | Thời gian làm: ${formatTime(r.elapsedSec)}`,
    `Điểm: ${r.correct}/${r.total} (${r.pct}%) | Thang 10: ${r.scale10}`,
    "--------------------------------------------------",
    ...r.details.map(d =>
      `Câu ${d.num} [${d.part}] - ${d.isCorrect ? "ĐÚNG" : d.isBlank ? "BỎ TRỐNG" : "SAI"}\n` +
      `  Q: ${d.question}\n  Bạn chọn: ${d.userLabel}\n  Đáp án: ${d.correctLabel}` +
      (d.explain ? `\n  Ghi chú: ${d.explain}` : "")
    )
  ];
  downloadBlob("ket-qua-tacb1.txt", lines.join("\n"), "text/plain;charset=utf-8");
}

/* ===================== HISTORY & WRONG BANK ===================== */
function saveHistoryRecord(r) {
  let hist = [];
  try { hist = JSON.parse(localStorage.getItem(LS_HISTORY) || "[]"); } catch (e) {}
  hist.unshift({
    date: r.date, title: r.title, correct: r.correct, total: r.total,
    scale10: r.scale10, pct: r.pct, elapsedSec: r.elapsedSec
  });
  localStorage.setItem(LS_HISTORY, JSON.stringify(hist.slice(0, 50)));
}

function getWrongBank() {
  try { return JSON.parse(localStorage.getItem(LS_WRONG) || "[]"); } catch (e) { return []; }
}

function updateWrongBank(details) {
  const bank = getWrongBank();
  const map = new Map(bank.map(x => [x.question, x]));
  details.forEach(d => {
    if (!d.isCorrect) {
      map.set(d.question, {
        part: d.part, passage: d.passage, question: d.question,
        options: d.options,
        correctIndex: d.isListening ? (d.options ? d.options.indexOf(d.correctLabel) : 0) : d.correctIndex,
        correctLabel: d.correctLabel,
        answerText: d.answerText || d.correctLabel,
        explain: d.explain, script: d.script
      });
    } else if (map.has(d.question)) {
      map.delete(d.question);
    }
  });
  localStorage.setItem(LS_WRONG, JSON.stringify(Array.from(map.values()).slice(0, 300)));
}

function renderHistoryAndWrongBank() {
  const bank = getWrongBank();
  document.getElementById("wrongBankCount").textContent = bank.length;
  document.getElementById("btnRetryWrongBank").disabled = bank.length === 0;

  let hist = [];
  try { hist = JSON.parse(localStorage.getItem(LS_HISTORY) || "[]"); } catch (e) {}
  const wrap = document.getElementById("historyTableWrap");
  if (!hist.length) {
    wrap.innerHTML = `<div class="muted small">Chưa có lịch sử bài làm nào.</div>`;
    return;
  }
  wrap.innerHTML = `<table>
    <thead><tr><th>Thời điểm</th><th>Bài thi</th><th>Kết quả</th><th>Điểm /10</th><th>Thời gian</th></tr></thead>
    <tbody>
      ${hist.map(h => `<tr>
        <td>${escapeHtml(h.date)}</td>
        <td>${escapeHtml(h.title)}</td>
        <td>${h.correct}/${h.total} (${h.pct}%)</td>
        <td><strong>${escapeHtml(h.scale10)}</strong></td>
        <td>${formatTime(h.elapsedSec)}</td>
      </tr>`).join("")}
    </tbody>
  </table>`;
}

function clearWrongBank() {
  localStorage.removeItem(LS_WRONG);
  renderHistoryAndWrongBank();
}
function clearHistory() {
  localStorage.removeItem(LS_HISTORY);
  renderHistoryAndWrongBank();
}

/* ===================== NAV ===================== */
function goHomeConfirm() {
  if (!document.getElementById("view-exam").classList.contains("hidden")) {
    openModal("Thoát về trang chủ?", "Tiến độ hiện tại đã được tự động lưu, bạn có thể bấm 'Tiếp tục làm bài' sau.", "Về trang chủ", goHome);
  } else {
    goHome();
  }
}

function goHome() {
  clearInterval(timerInterval);
  destroyYtPlayer();
  document.getElementById("stagePill").classList.add("hidden");
  document.getElementById("timerPill").classList.add("hidden");
  document.getElementById("progressFill").style.width = "0%";
  checkDraftBanner();
  renderRwStatus();
  renderHistoryAndWrongBank();
  showView("view-home");
}
</script>
</body>
</html>
"""

final_html = html_template.replace("__KET_JSON__", ket_json).replace("__RW_JSON__", rw_json)

out_path = "tacb1-thi-thu-60p.html"
with open(out_path, "w", encoding="utf-8") as f:
    f.write(final_html)

print(f"Wrote {out_path} ({len(final_html):,} bytes)")

# Verify embedded JS syntax if node is available
import subprocess, shutil
if shutil.which("node"):
    scripts = re.findall(r"<script>([\s\S]*?)</script>", final_html)
    for i, sc in enumerate(scripts):
        tmp = f"_chk_{i}.js"
        with open(tmp, "w", encoding="utf-8") as sf:
            sf.write(sc)
        res = subprocess.run(["node", "--check", tmp], capture_output=True, text=True)
        os.remove(tmp)
        print(f"Script #{i} syntax check:", "OK" if res.returncode == 0 else res.stderr)
else:
    print("node not available; skipping node --check")

