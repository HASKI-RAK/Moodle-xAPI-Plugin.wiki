# // Forum

### User opened a topic in a forum and may have uploaded more that a message
'\mod_forum\event\assessable_uploaded' => 'mod_forum\assessable_uploaded',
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
      "id": "http://activitystrea.ms/schema/1.0/add",
      "display": {
        "en": "uploaded"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/forum/discuss.php?d=2&parent2",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/assessment",
        "name": {
          "en": "Assessable"
        },
        "description": {
          "en": "the forum assessable"
        }
      }
    },
    "timestamp": "2023-08-16T10:24:38+01:00",
    "result": {
      "response": "Hello dudes and dudettes"
    },
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\assessable_uploaded",
          "event_function": "\\src\\transformer\\events\\mod_forum\\assessable_uploaded"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
              }
            }
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/discuss.php?d=2",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/discussion",
              "name": {
                "en": "an announcement"
              },
              "description": {
                "en": "the forum discussion"
              }
            }
          }
        ],
        "other": [
          {
            "id": "http://127.0.0.1:8080/mod/forum/discuss.php?d=2#p2",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-reply",
              "description": {
                "en": "the forum discussion post"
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

### User viewed instance-list of forum activity in a course
'\mod_forum\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',
I could not find the path how to find the list view, only the direct moodle url (with the help of moodle github code search) 
Moodle-Url = http://localhost/mod/forum/index.php?id=2 (courseId = 2)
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
      "id": "http://127.0.0.1:8080/mod/forum/index.php?id=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/collection-simple",
        "name": {
          "en": "list of module instances"
        },
        "description": {
          "en": "list of instances for the course module forum"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-11T13:14:25+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\course_module_instance_list_viewed",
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

### User clicked on the Announcement-Activity
'\mod_forum\event\course_module_viewed' => 'mod_forum\course_module_viewed',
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
      "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/forum-topic",
        "name": {
          "en": "Announcements"
        },
        "description": {
          "en": "the module forum of the course"
        }
      }
    },
    "timestamp": "2023-08-16T10:34:39+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\course_module_viewed",
          "event_function": "\\src\\transformer\\events\\mod_forum\\course_module_viewed"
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
  },
```

### User searched in a forum
'\mod_forum\event\course_searched' => 'mod_forum\course_searched',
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
      "id": "http://activitystrea.ms/schema/1.0/search",
      "display": {
        "en": "searched"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080mod/forum/search.php?id=2&search=hello",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/tag",
        "name": {
          "en": "term hello"
        },
        "description": {
          "en": "the searched query"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-16T15:02:32+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\course_searched",
          "event_function": "\\src\\transformer\\events\\mod_forum\\course_searched"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "not available"
              },
              "description": {
                "en": "deleted"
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

### User created a topic inside of the Announcement-Activity
'\mod_forum\event\discussion_created' => 'mod_forum\discussion_created',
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
      "id": "http://127.0.0.1:8080/mod/forum/discuss.php?d=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/discussion",
        "name": {
          "en": "an announcement"
        },
        "description": {
          "en": "the forum discussion"
        }
      }
    },
    "timestamp": "2023-08-16T10:24:38+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\discussion_created",
          "event_function": "\\src\\transformer\\events\\mod_forum\\discussion_created"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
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

### User deleted a discussion inside the Announcement-Activity
'\mod_forum\event\discussion_deleted' => 'mod_forum\discussion_deleted',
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
      "id": "http://127.0.0.1:8080/mod/forum/discuss.php?d=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/discussion",
        "name": {
          "en": "discussion id 2"
        },
        "description": {
          "en": "deleted"
        }
      }
    },
    "timestamp": "2023-08-16T10:34:51+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\discussion_deleted",
          "event_function": "\\src\\transformer\\events\\mod_forum\\discussion_deleted"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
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

### User opened a discussion inside the Announcement-Activity
'\mod_forum\event\discussion_viewed' => 'mod_forum\discussion_viewed',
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
      "id": "http://127.0.0.1:8080/mod/forum/discuss.php?d=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/discussion",
        "name": {
          "en": "an announcement"
        },
        "description": {
          "en": "the forum discussion"
        }
      }
    },
    "timestamp": "2023-08-16T10:24:46+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\discussion_viewed",
          "event_function": "\\src\\transformer\\events\\mod_forum\\discussion_viewed"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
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

### User subscribed to a forum discussion (subscription has to be optional)
'\mod_forum\event\discussion_subscription_created' => 'mod_forum\discussion_subscription_created',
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
      "id": "http://adlnet.gov/expapi/verbs/registered",
      "display": {
        "en": "subscribed to"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/forum/subscribe.php?id=1&d=3",
      "definition": {
        "type": "http://vocab.xapi.fr/activities/registration",
        "name": {
          "en": "discussion okdioki"
        },
        "description": {
          "en": "the subscription to the forum discussion"
        }
      }
    },
    "timestamp": "2023-08-16T15:11:26+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\discussion_subscription_created",
          "event_function": "\\src\\transformer\\events\\mod_forum\\discussion_subscription_created"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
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

### User unsubscribed from a forum discussion (subscription has to be optional)
'\mod_forum\event\discussion_subscription_deleted' => 'mod_forum\discussion_subscription_deleted',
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
      "id": "http://id.tincanapi.com/verb/unregistered",
      "display": {
        "en": "unsubscribed from"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/forum/subscribe.php?id=1&d=3",
      "definition": {
        "type": "http://vocab.xapi.fr/activities/registration",
        "name": {
          "en": "discussion okdioki"
        },
        "description": {
          "en": "the subscription to the forum discussion"
        }
      }
    },
    "timestamp": "2023-08-16T15:19:18+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\discussion_subscription_deleted",
          "event_function": "\\src\\transformer\\events\\mod_forum\\discussion_subscription_deleted"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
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

### User replied to a topic inside the Announcement-Activity
'\mod_forum\event\post_created' => 'mod_forum\post_created',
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
      "id": "http://id.tincanapi.com/verb/replied",
      "display": {
        "en": "replied to"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/forum/discuss.php?d=3",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/discussion",
        "name": {
          "en": "okdioki"
        },
        "description": {
          "en": "the forum discussion"
        }
      }
    },
    "timestamp": "2023-08-16T10:37:25+01:00",
    "result": {
      "response": "i do not see it that way"
    },
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\post_created",
          "event_function": "\\src\\transformer\\events\\mod_forum\\post_created"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
              }
            }
          }
        ],
        "other": [
          {
            "id": "http://127.0.0.1:8080/mod/forum/discuss.php?d=3#p4",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-reply",
              "description": {
                "en": "the forum discussion post"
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

### User deleted reply to a topic inside the Announcement-Activity
'\mod_forum\event\post_deleted' => 'mod_forum\post_deleted',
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
      "id": "http://127.0.0.1:8080/mod/forum/discuss.php?d=3",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/discussion",
        "name": {
          "en": "okdioki"
        },
        "description": {
          "en": "the forum discussion"
        }
      }
    },
    "timestamp": "2023-08-16T10:39:16+01:00",
    "result": {
      "response": "post id 5"
    },
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\post_deleted",
          "event_function": "\\src\\transformer\\events\\mod_forum\\post_deleted"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
              }
            }
          }
        ],
        "other": [
          {
            "id": "http://127.0.0.1:8080/mod/forum/discuss.php?d=3#p5",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-reply",
              "description": {
                "en": "the forum discussion post"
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

### User updated a reply on a topic insde of Announcement-Activity
'\mod_forum\event\post_updated' => 'mod_forum\post_updated',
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
      "id": "http://activitystrea.ms/schema/1.0/update",
      "display": {
        "en": "updated"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/forum/discuss.php?d=3",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/discussion",
        "name": {
          "en": "okdioki"
        },
        "description": {
          "en": "the forum discussion"
        }
      }
    },
    "timestamp": "2023-08-16T10:40:04+01:00",
    "result": {
      "response": "i do not see it that way, or do it?"
    },
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\post_updated",
          "event_function": "\\src\\transformer\\events\\mod_forum\\post_updated"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
              }
            }
          }
        ],
        "other": [
          {
            "id": "http://127.0.0.1:8080/mod/forum/discuss.php?d=3#p4",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-reply",
              "description": {
                "en": "the forum discussion post"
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

### User sets his Readtracking preference to "No" (Readtracking has to be enabled)
'\mod_forum\event\readtracking_disabled' => 'mod_forum\readtracking_disabled',
User has to enable Forum tracking himself before (Profile->Preferences->Forum Pref.). Event will trigger inside of a Forum, when a user disables the Tracking.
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
      "id": "http://id.tincanapi.com/verb/disabled",
      "display": {
        "en": "disabled readtracking in"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/discussion",
        "name": {
          "en": "Announcements"
        },
        "description": {
          "en": "the forum activity"
        }
      }
    },
    "timestamp": "2023-08-16T15:31:22+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\readtracking_disabled",
          "event_function": "\\src\\transformer\\events\\mod_forum\\readtracking_disabled"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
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

### User sets his Readtracking preference to "Yes" (Readtracking has to be enabled)
'\mod_forum\event\readtracking_enabled' => 'mod_forum\readtracking_enabled',
User has to enable Forum tracking himself before (Profile->Preferences->Forum Pref.). Event will trigger inside of a Forum, when a user disables the Tracking.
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
      "id": "http://id.tincanapi.com/verb/enabled",
      "display": {
        "en": "enabled readtracking in"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/discussion",
        "name": {
          "en": "Announcements"
        },
        "description": {
          "en": "the forum activity"
        }
      }
    },
    "timestamp": "2023-08-16T15:33:12+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\readtracking_enabled",
          "event_function": "\\src\\transformer\\events\\mod_forum\\readtracking_enabled"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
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

### User subsribed to a forum discussion
'\mod_forum\event\subscription_created' => 'mod_forum\subscription_created',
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
      "id": "http://adlnet.gov/expapi/verbs/registered",
      "display": {
        "en": "subscribed to"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/forum/subscribe.php?id=1&d=3",
      "definition": {
        "type": "http://vocab.xapi.fr/activities/registration",
        "name": {
          "en": "discussion okdioki"
        },
        "description": {
          "en": "the subscription to the forum discussion"
        }
      }
    },
    "timestamp": "2023-08-16T15:34:21+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\discussion_subscription_created",
          "event_function": "\\src\\transformer\\events\\mod_forum\\discussion_subscription_created"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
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

### User unsubscribed from a forum discussion
'\mod_forum\event\subscription_deleted' => 'mod_forum\subscription_deleted',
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
      "id": "http://id.tincanapi.com/verb/unregistered",
      "display": {
        "en": "unsubscribed from"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/forum/subscribe.php?id=1&d=3",
      "definition": {
        "type": "http://vocab.xapi.fr/activities/registration",
        "name": {
          "en": "discussion okdioki"
        },
        "description": {
          "en": "the subscription to the forum discussion"
        }
      }
    },
    "timestamp": "2023-08-16T15:34:19+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\discussion_subscription_deleted",
          "event_function": "\\src\\transformer\\events\\mod_forum\\discussion_subscription_deleted"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/forum/view.php?id=1",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/forum-topic",
              "name": {
                "en": "Announcements"
              },
              "description": {
                "en": "the module forum of the course"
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

### User watched the Forum posts of a User
'\mod_forum\event\user_report_viewed' => 'mod_forum\user_report_viewed',
This event will get called, if you navigate to a Userprofile and click on "Forum posts", to get the post history of this User.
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
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/user-profile",
        "name": {
          "en": "forum posts of Admin User"
        },
        "description": {
          "en": "The report of the posts created by the actor"
        },
        "extensions": {
          "https://moodle.org/xapi/extensions/user_id": "2",
          "https://moodle.org/xapi/extensions/course_id": "1"
        }
      },
      "id": "http://127.0.0.1:8080/mod/forum/user.php?id=2&course=1"
    },
    "timestamp": "2023-08-16T15:41:41+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_forum\\event\\user_report_viewed",
          "event_function": "\\src\\transformer\\events\\mod_forum\\user_report_viewed"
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
  },
```
