# // Choice.

### User chose an answer and submitted it
'\mod_choice\event\answer_created' => 'mod_choice\answer_created',
```
{
    "actor": {
      "name": "Admin User",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "2"
      }
    },
    "verb": {
      "id": "http://activitystrea.ms/schema/1.0/create",
      "display": {
        "en": "created"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/choice/view.php?id=19",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/cmi.interaction",
        "interactionType": "choice",
        "name": {
          "en": "Red or Blue pill"
        },
        "description": {
          "en": "the choice activity"
        }
      }
    },
    "timestamp": "2023-08-16T14:29:50+01:00",
    "result": {
      "response": "Red"
    },
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_choice\\event\\answer_created",
          "event_function": "\\src\\transformer\\events\\mod_choice\\answer_created"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=4",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "Kurs 3"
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
            "id": "http://127.0.0.1:8080/mod/choice/view.php?id=19",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/poll",
              "name": {
                "en": "Red or Blue pill"
              },
              "description": {
                "en": "the module choice of the course"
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

### User resetted his choice (has to be enabled)
'\mod_choice\event\answer_deleted' => 'mod_choice\answer_deleted',
```
{
    "actor": {
      "name": "Admin User",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "2"
      }
    },
    "verb": {
      "id": "http://activitystrea.ms/schema/1.0/delete",
      "display": {
        "en": "deleted"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/choice/view.php?id=19",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/cmi.interaction",
        "interactionType": "choice",
        "name": {
          "en": "Red or Blue pill"
        },
        "description": {
          "en": "the choice activity"
        }
      }
    },
    "timestamp": "2023-08-16T14:31:16+01:00",
    "result": {
      "response": "Red"
    },
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_choice\\event\\answer_deleted",
          "event_function": "\\src\\transformer\\events\\mod_choice\\answer_deleted"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=4",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "Kurs 3"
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
            "id": "http://127.0.0.1:8080/mod/choice/view.php?id=19",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/poll",
              "name": {
                "en": "Red or Blue pill"
              },
              "description": {
                "en": "the module choice of the course"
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

### User watched a list with all choice-activities in a course
'\mod_choice\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',I could not find the path how to find the list view, only the direct moodle url (with the help of moodle github code search)
Moodle-Url = http://localhost/mod/choice/index.php?id=2 (courseId = 2)
```
  {
    "actor": {
      "name": "Admin User",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "2"
      }
    },
    "verb": {
      "id": "http://activitystrea.ms/schema/1.0/delete",
      "display": {
        "en": "deleted"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/choice/view.php?id=19",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/cmi.interaction",
        "interactionType": "choice",
        "name": {
          "en": "Red or Blue pill"
        },
        "description": {
          "en": "the choice activity"
        }
      }
    },
    "timestamp": "2023-08-16T14:31:16+01:00",
    "result": {
      "response": "Red"
    },
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_choice\\event\\answer_deleted",
          "event_function": "\\src\\transformer\\events\\mod_choice\\answer_deleted"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=4",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "Kurs 3"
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
            "id": "http://127.0.0.1:8080/mod/choice/view.php?id=19",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/poll",
              "name": {
                "en": "Red or Blue pill"
              },
              "description": {
                "en": "the module choice of the course"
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

### User clicked on choice-activity
'\mod_choice\event\course_module_viewed' => 'mod_choice\course_module_viewed',
```
{
    "actor": {
      "name": "Admin User",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "2"
      }
    },
    "verb": {
      "id": "http://id.tincanapi.com/verb/viewed",
      "display": {
        "en": "viewed"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/choice/view.php?id=19",
      "definition": {
        "type": "http://vocab.xapi.fr/activities/poll",
        "name": {
          "en": "Red or Blue pill"
        },
        "description": {
          "en": "the module choice of the course"
        }
      }
    },
    "timestamp": "2023-08-16T14:30:57+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_choice\\event\\course_module_viewed",
          "event_function": "\\src\\transformer\\events\\mod_choice\\course_module_viewed"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=4",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "Kurs 3"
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