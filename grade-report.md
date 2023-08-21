# // Grade report.
### User looked at his Grades listing all courses
'\gradereport_overview\event\grade_report_viewed' => 'gradereport_overview\grade_report_viewed',
In the User Account, click top right on the user Avatar and select "Grades". Or inside a course click on Grades and get the summary view.
```
{
    "actor": {
      "name": "Dimitri Bigler",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "7"
      }
    },
    "verb": {
      "id": "http://id.tincanapi.com/verb/viewed",
      "display": {
        "en": "viewed"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/grade/report/overview/index.php",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/user-profile",
        "name": {
          "en": "grade overview report of Dimitri Bigler"
        },
        "extensions": {
          "https://moodle.org/xapi/extensions/user_id": "7",
          "https://w3id.org/learning-analytics/learning-management-system/external-id": null
        },
        "description": {
          "en": "the grade report of the actor"
        }
      }
    },
    "timestamp": "2023-08-14T14:03:26+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\gradereport_overview\\event\\grade_report_viewed",
          "event_function": "\\src\\transformer\\events\\gradereport_overview\\grade_report_viewed"
        }
      },
      "contextActivities": {
        "grouping": [
          {
            "id": "http://127.0.0.1:8080",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms",
              "name": {
                "en": "New Site"
              },
              "description": {
                "en": "description of the site: Moodle powered by Bitnami"
              }
            }
          }
        ],
        "category": [
          {
            "id": "http://moodle.org",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/source",
              "name": {
                "en": "Moodle"
              },
              "description": {
                "en": ""
              }
            }
          }
        ]
      }
    }
  }
```

### User looked at all Grades of a specific course
'\gradereport_user\event\grade_report_viewed' => 'gradereport_user\grade_report_viewed',
User either navigates through a course and selects "Grades". Here he can find the User report, to view all his Grades.
```
{
    "actor": {
      "name": "Dimitri Bigler",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "7"
      }
    },
    "verb": {
      "id": "http://id.tincanapi.com/verb/viewed",
      "display": {
        "en": "viewed"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/grade/report/user/index.php?id=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/user-profile",
        "name": {
          "en": "grade user report of Dimitri Bigler"
        },
        "extensions": {
          "https://moodle.org/xapi/extensions/user_id": "7",
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        },
        "description": {
          "en": "the grade report of the actor"
        }
      }
    },
    "timestamp": "2023-08-14T14:11:56+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\gradereport_user\\event\\grade_report_viewed",
          "event_function": "\\src\\transformer\\events\\gradereport_user\\grade_report_viewed"
        }
      },
      "contextActivities": {
        "grouping": [
          {
            "id": "http://127.0.0.1:8080",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms",
              "name": {
                "en": "New Site"
              },
              "description": {
                "en": "description of the site: Moodle powered by Bitnami"
              }
            }
          },
          {
            "id": "http://127.0.0.1:8080/course/view.php?id=2",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "Kurs-1"
              },
              "description": {
                "en": ""
              },
              "extensions": {
                "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
              }
            }
          }
        ],
        "category": [
          {
            "id": "http://moodle.org",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/source",
              "name": {
                "en": "Moodle"
              },
              "description": {
                "en": ""
              }
            }
          }
        ]
      }
    }
  }
```