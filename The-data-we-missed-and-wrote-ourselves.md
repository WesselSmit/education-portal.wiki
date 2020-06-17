At the beginning of the project, we received several JSONs from the client containing dummy data corresponding to the real data. This is dummy data because it contains personal information lik his schedule and studyresults. While building our application, we used this data to render various widgets in the dashboard. However when we compared the primary needs of the students with the supplied JSONs, we noticed some data was missing. We wrote this data ourselves as described below.

* **course-overview.json**  
To make it possible to navigate through the quarters and years, we needed data from the different courses that the student followed during his study. This data was not available so we wrote it ourselves. The data has the following structure: An array with n object per year containing four arrays of each quarter containing an array with the various courses and associated teachers. The data that is even more relevant is the data of the lecturers. This makes it possible when the student clicks on a lecturer in the interface the student can get more information about that lecturer.

<details><summary>course-overview.json - Snippet</summary>

```js
[{
    "year": 1,
    "quarters": [{
        "quarter": 1,
        "courses": [{
                "course": "Project 1 Individueel",
                "lecturers": ["Nicky Heijmen"]
            },
            {
                "course": "Internet Standaarden",
                "lecturers": ["Walter Giannuzzi"]
            },
            {
                "course": "Content",
                "lecturers": ["Pauline Hoogweg"]
            },
            {
                "course": "Vormgeving",
                "lecturers": ["Djie Han Thung"]
            }
        ]
    }, {
        "quarter": 2,
        "courses": [{
                "course": "Project 1 Team",
                "lecturers": ["Elise Luttik"]
            },
            {
                "course": "Human Computer Interaction",
                "lecturers": ["Fransiska Groenland"]
            },
            {
                "course": "User Centred Design",
                "lecturers": ["Valine Convent"]
            },
            {
                "course": "Ontwerpgeschiedenis",
                "lecturers": ["Karin van den Driesche"]
            }
        ]
    }, {
        "quarter": 3,
        "courses": [{
                "course": "Project 2 Individueel",
                "lecturers": ["Kai Giuseppin"]
            },
            {
                "course": "Web Applicaties",
                "lecturers": ["Ilja Meewezen"]
            },
            {
                "course": "New Product Development",
                "lecturers": ["Bianca Oei"]
            },
            {
                "course": "Visual Interface Design",
                "lecturers": ["Fransiska Groenland"]
            }
        ]
    }, {
        "quarter": 4,
        "courses": [{
                "course": "Project 2 Team",
                "lecturers": ["Micky van Zeijl"]
            },
            {
                "course": "Inleiding Programmeren",
                "lecturers": ["Laura Benvenuti"]
            },
            {
                "course": "Informatie Architectuur",
                "lecturers": ["Bart Schoenmakers"]
            },
            {
                "course": "Maatschappij en Interactie",
                "lecturers": ["Micky van Zeijl"]
            }
        ]
    }]
}]
```
</details>

<hr>

* **resource-page-content.json**  
The information about all the external resources was an addition of ourselfs and therefore no data was available. We had to write this ourselves. For our app we wrote the data for a single page to give the client an idea because otherwise it would take a lot of time to do this. The data has the following structure: an array with multiple objects containing the title, the link, link text for the button and an array with the different sections and the content.

<details><summary>resource-page-content.json - Snippet</summary>

```js
[{
    "id": 1,
    "title": "Brightspace",
    "route": "brightspace",
    "link": {
        "url": "https://dlo.mijnhva.nl",
        "text": "Naar Brightspace"
    },
    "sections": [{
            "id": 1,
            "title": "Welke informatie kan je vinden op",
            "content": [{
                "text": "Brightspace is het verzamelpunt waar je al het digitale onderwijsmateriaal kunt vinden. Je kunt meer informatie vinden van de vakken die je volgt of gaat volgen en is er een overzicht van alle leeractiviteiten: opdrachten, quizzes en discussies. Hier kun je eventueel ook up-to-date blijven van de laatste meldingen van je vakken, nieuwe cijfers en nieuw studiemateriaal."
            }]
        },
        {
            "id": 2,
            "title": "Hoe kan je informatie vinden op",
            "content": [{
                "text": "De navigatie op Brightspace bestaat uit twee navigatiebalken. Je hebt de hoofdnavigatie om door de website te navigeren en je hebt de subnavigatie om door een course te navigeren. In de hoofdnavigatie kun je navigeren naar: alle vakken, mail, meldingen, notificaties en je account. In de subnavigatie kun je naar: de hoofdpagina van een vak, de content (alle leeractiviteiten en studiemateriaal), overzicht van alle leeractiviteiten (opdrachten, quizzes en discussies) en administratie (cijfers en FAQ)."
            }]
        },
        {
            "id": 3,
            "title": "Waarom staat dit op een externe website?",
            "content": [{
                "text": "In 2016 was het de visie en het doel van de HvA om een Digitale Leeromgeving te realiseren. Dit kwam voort uit input van studenten, docenten en ondersteuners vanuit alle faculteiten. Na een aantal bijeenkomsten waren de belangrijkste eisen en wensen verzameld waar het leermanagementsysteem aan moest voldoen. Uiteindelijk is dit Brightspace geworden en is dit de verzamelplek waar studenten en docenten allerlei verschillende content met elkaar uit kunnen wisselen en de student informatie kan vinden over zijn vakken."
            }]
        },
        {
            "id": 4,
            "title": "Waar kan je naar toe voor extra hulp?",
            "content": [{
                    "text": "Als je extra hulp nodig hebt voor het gebruik maken van Brightspace heeft de HvA een punt aangemaakt waar je informatie kan vinden. Hier vindt je FAQ’s, video’s en een Quick Start Guide."
                },
                {
                    "link": {
                        "text": "Brightspace informatiepagina",
                        "url": "https://help.mijnhva.nl/nl/student/brightspace/Paginas/default.aspx"
                    }
                }
            ]
        }
    ]
}]
```
</details>

<hr>

* **study-progress.json**  
From the client we got the data with the latest results but we also wanted to give the student an indication of his study progress. Therefore we had to write our own JSON. This is a really simple JSON which contains the following structure: an array with multiple objects with a study year, current year (true, false) and an object with the available study points and the achieved study points.

<details><summary>study-progress.json - Snippet</summary>

```js
[{
        "id": 0,
        "studyYear": "1",
        "currentYear": false,
        "studypoints": {
            "available": 60,
            "achieved": 60
        }
    },
    {
        "id": 1,
        "studyYear": "2",
        "currentYear": false,
        "studypoints": {
            "available": 60,
            "achieved": 60
        }
    },
    {
        "id": 2,
        "studyYear": "3",
        "currentYear": true,
        "studypoints": {
            "available": 60,
            "achieved": 30
        }
    }
]
```
</details>

<hr>

* **urgent-announcements.json**  
From our client we received a JSON with announcements but we wanted to implement our own urgent announcements so we had to write our own data to add this feature to our application. This JSON has the following structure: an array with multiple object containing: a unique id, title, content, time before to appear on the interface, urgent (true, false) and tags.

<details><summary>urgent-announcements.json - Snippet</summary>

```js
{
    "announcements": [{
        "newsItemId": "3a502d02-a19a-11ea-bb37-0242ac130002", //random generated
        "title": "Les uitval",
        "content": "Ronald Merkuur is ziek, je Project ISGA les van 14:00 - 15:30 vervalt",
        "secondsBeforeShow": "20",
        "urgent": true,
        "tags": []
    }]
}
```
</details>