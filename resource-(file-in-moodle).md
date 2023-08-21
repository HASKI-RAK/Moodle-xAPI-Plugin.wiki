# // Resource. (File in Moodle)

### User viewed instance-list of resource activity in a course
'\mod_resource\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',
I could not find the path how to find the list view, only the direct moodle url (with the help of moodle github code search) Moodle-Url = (http://localhost/mod/resource/index.php?id=2)(courseId = 2)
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
      "id": "http://127.0.0.1:8080/mod/resource/index.php?id=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/collection-simple",
        "name": {
          "en": "list of module instances"
        },
        "description": {
          "en": "list of instances for the course module resource"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-18T11:55:29+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_resource\\event\\course_module_instance_list_viewed",
          "event_function": "\\src\\transformer\\events\\all\\course_module_instance_list_viewed"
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

### User clicked on a resource/file in a course
'\mod_resource\event\course_module_viewed' => 'mod_resource\course_module_viewed',
Every File that does not have a moodle activity to represent it, will be treated as resource.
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
      "id": "http://127.0.0.1:8080/mod/resource/view.php?id=28",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/resource",
        "name": {
          "en": "hello"
        },
        "description": {
          "en": "the module resource of the course"
        }
      }
    },
    "timestamp": "2023-08-18T11:51:23+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_resource\\event\\course_module_viewed",
          "event_function": "\\src\\transformer\\events\\mod_resource\\course_module_viewed"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=5",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "Kurs 4"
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
  },
```