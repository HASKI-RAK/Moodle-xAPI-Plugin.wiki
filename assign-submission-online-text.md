# // Assign submission online text.
### User uploaded a file to the online submission
'\assignsubmission_onlinetext\event\assessable_uploaded' => 'assignsubmission_onlinetext\assessable_uploaded',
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
      "id": "http://activitystrea.ms/schema/1.0/add",
      "display": {
        "en": "uploaded"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/assign/view.php?id=11",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/article",
        "name": {
          "en": "online text"
        },
        "description": {
          "en": "the assignment assessable"
        }
      }
    },
    "timestamp": "2023-08-16T14:12:46+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\assignsubmission_onlinetext\\event\\assessable_uploaded",
          "event_function": "\\src\\transformer\\events\\assignsubmission_onlinetext\\assessable_uploaded"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=3",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "Kurs-2"
              },
              "description": {
                "en": "Hallo dear friend, how are you today. This is hopefully what is called \"course Information\"."
              },
              "extensions": {
                "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
              }
            }
          },
          {
            "id": "http://127.0.0.1:8080/mod/assign/view.php?id=11",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/assignment",
              "name": {
                "en": "Test assignment"
              },
              "description": {
                "en": "the assignment activity"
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
  },
```

### User submitted plain Text to the assignment (Only on creation)
'\assignsubmission_onlinetext\event\submission_created' => 'assignsubmission_onlinetext\submission_created',
User created the Submission with text submitted in it.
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
      "id": "http://127.0.0.1:8080/mod/assign/view.php?id=11",
      "definition": {
        "type": "http://vocab.xapi.fr/activities/assignment",
        "name": {
          "en": "Test assignment"
        },
        "description": {
          "en": "the assignment activity"
        }
      }
    },
    "timestamp": "2023-08-14T10:13:28+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_assign\\event\\remove_submission_form_viewed",
          "event_function": "\\src\\transformer\\events\\mod_assign\\remove_submission_form_viewed"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=3",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "Kurs-2"
              },
              "description": {
                "en": ""
              },
              "extensions": {
                "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
              }
            }
          },
          {
            "id": "http://127.0.0.1:8080/mod/assign/view.php?id=11",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/assignment",
              "name": {
                "en": "Test assignment"
              },
              "description": {
                "en": "the module assign of the course"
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
  },
```

### User updated his submission
'\assignsubmission_onlinetext\event\submission_updated' => 'assignsubmission_onlinetext\submission_updated',
User can only update their submission before submitting it. 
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
      "id": "http://activitystrea.ms/schema/1.0/update",
      "display": {
        "en": "updated"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/assign/view.php?id=11",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/assessment",
        "name": {
          "en": "Assignment submission"
        },
        "description": {
          "en": "the assignment submission"
        }
      }
    },
    "timestamp": "2023-08-16T14:14:57+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\assignsubmission_file\\event\\submission_updated",
          "event_function": "\\src\\transformer\\events\\assignsubmission_file\\submission_updated"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=3",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "Kurs-2"
              },
              "description": {
                "en": "Hallo dear friend, how are you today. This is hopefully what is called \"course Information\"."
              },
              "extensions": {
                "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
              }
            }
          },
          {
            "id": "http://127.0.0.1:8080/mod/assign/view.php?id=11",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/assignment",
              "name": {
                "en": "Test assignment"
              },
              "description": {
                "en": "the assignment activity"
              }
            }
          },
          {
            "id": "http://127.0.0.1:8080/mod/assign/view.php?id=11",
            "definition": {
              "type": "http://activitystrea.ms/schema/1.0/file",
              "name": {
                "en": "file"
              },
              "description": {
                "en": "the assignment assessable"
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
  },
```