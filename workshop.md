# // Workshop.

### User uploaded a file to his submission
'\mod_workshop\event\assessable_uploaded' => 'mod_workshop\assessable_uploaded',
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
      "id": "http://127.0.0.1:8080/mod/workshop/submission.php?cmid=36&id=1",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/assessment",
        "name": {
          "en": "This is my submission"
        },
        "description": {
          "en": "the workshop assessable"
        }
      }
    },
    "timestamp": "2023-08-21T08:39:17+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_workshop\\event\\assessable_uploaded",
          "event_function": "\\src\\transformer\\events\\mod_workshop\\assessable_uploaded"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=6",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "oh boy 2"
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
            "id": "http://127.0.0.1:8080/mod/workshop/view.php?id=36",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/workshop",
              "name": {
                "en": "What a workshop we doing boss"
              },
              "description": {
                "en": "the module workshop of the course"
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

### User viewed instance-list of workshop activity in a course
'\mod_workshop\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',
I could not find the path how to find the list view, only the direct moodle url (with the help of moodle github code search) Moodle-Url = (http://localhost/mod/workshop/index.php?id=2) (courseId = 2)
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
      "id": "http://127.0.0.1:8080/mod/workshop/index.php?id=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/collection-simple",
        "name": {
          "en": "list of module instances"
        },
        "description": {
          "en": "list of instances for the course module workshop"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-21T08:54:21+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_workshop\\event\\course_module_instance_list_viewed",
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

### User clicked on workshop activity in a course
'\mod_workshop\event\course_module_viewed' => 'mod_workshop\course_module_viewed',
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
      "id": "http://127.0.0.1:8080/mod/workshop/view.php?id=36",
      "definition": {
        "type": "http://vocab.xapi.fr/activities/workshop",
        "name": {
          "en": "What a workshop we doing boss"
        },
        "description": {
          "en": "the module workshop of the course"
        }
      }
    },
    "timestamp": "2023-08-21T08:30:19+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_workshop\\event\\course_module_viewed",
          "event_function": "\\src\\transformer\\events\\mod_workshop\\course_module_viewed"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=6",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "oh boy 2"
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

### User assessed the work of another User in a workshop
'\mod_workshop\event\submission_assessed' => 'mod_workshop\submission_assessed',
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
      "id": "http://vocab.xapi.fr/verbs/was-assessed",
      "display": {
        "en": "assessed"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/workshop/assessment.php?asid=3",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/review",
        "name": {
          "en": "Assessment"
        },
        "description": {
          "en": "the workshop assessment"
        }
      }
    },
    "timestamp": "2023-08-21T08:51:08+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_workshop\\event\\submission_assessed",
          "event_function": "\\src\\transformer\\events\\mod_workshop\\submission_assessed"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=6",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "oh boy 2"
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
            "id": "http://127.0.0.1:8080/mod/workshop/view.php?id=36",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/workshop",
              "name": {
                "en": "What a workshop we doing boss"
              },
              "description": {
                "en": "the module workshop of the course"
              }
            }
          },
          {
            "id": "http://127.0.0.1:8080/mod/workshop/submission.php?cmid=36&id=3",
            "definition": {
              "type": "http://adlnet.gov/expapi/activities/assessment",
              "name": {
                "en": "assessable id 3"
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
  },
```

### User created a submission in a workshop
'\mod_workshop\event\submission_created' => 'mod_workshop\submission_created',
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
      "id": "http://activitystrea.ms/schema/1.0/create",
      "display": {
        "en": "created"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/workshop/submission.php?cmid=36&id=1",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/assessment",
        "name": {
          "en": "This is my submission"
        },
        "description": {
          "en": "the workshop assessable"
        }
      }
    },
    "timestamp": "2023-08-21T08:39:17+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_workshop\\event\\submission_created",
          "event_function": "\\src\\transformer\\events\\mod_workshop\\submission_created"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=6",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "oh boy 2"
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
            "id": "http://127.0.0.1:8080/mod/workshop/view.php?id=36",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/workshop",
              "name": {
                "en": "What a workshop we doing boss"
              },
              "description": {
                "en": "the module workshop of the course"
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

### User deleted his submission in a workshop
'\mod_workshop\event\submission_deleted' => 'mod_workshop\submission_deleted',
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
      "id": "http://activitystrea.ms/schema/1.0/delete",
      "display": {
        "en": "deleted"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/workshop/submission.php?cmid=37&id=3",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/assessment",
        "name": {
          "en": "assessable id 3"
        },
        "description": {
          "en": "deleted"
        }
      }
    },
    "timestamp": "2023-08-21T08:59:12+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_workshop\\event\\submission_deleted",
          "event_function": "\\src\\transformer\\events\\mod_workshop\\submission_deleted"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=6",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "oh boy 2"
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
            "id": "http://127.0.0.1:8080/mod/workshop/view.php?id=37",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/workshop",
              "name": {
                "en": "another workshop"
              },
              "description": {
                "en": "the module workshop of the course"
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

### User updated his assessment for another User
'\mod_workshop\event\submission_reassessed' => 'mod_workshop\submission_reassessed',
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
      "id": "http://vocab.xapi.fr/verbs/was-assessed",
      "display": {
        "en": "reassessed"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/workshop/assessment.php?asid=3",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/review",
        "name": {
          "en": "Assessment"
        },
        "description": {
          "en": "the workshop assessment"
        }
      }
    },
    "timestamp": "2023-08-21T08:51:21+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_workshop\\event\\submission_reassessed",
          "event_function": "\\src\\transformer\\events\\mod_workshop\\submission_reassessed"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=6",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "oh boy 2"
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
            "id": "http://127.0.0.1:8080/mod/workshop/view.php?id=36",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/workshop",
              "name": {
                "en": "What a workshop we doing boss"
              },
              "description": {
                "en": "the module workshop of the course"
              }
            }
          },
          {
            "id": "http://127.0.0.1:8080/mod/workshop/submission.php?cmid=36&id=3",
            "definition": {
              "type": "http://adlnet.gov/expapi/activities/assessment",
              "name": {
                "en": "assessable id 3"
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
  },
```

### User edited the submission in a workshop 
'\mod_workshop\event\submission_updated' => 'mod_workshop\submission_updated',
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
      "id": "http://127.0.0.1:8080/mod/workshop/submission.php?cmid=36&id=1",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/assessment",
        "name": {
          "en": "This is my submission"
        },
        "description": {
          "en": "the workshop assessable"
        }
      }
    },
    "timestamp": "2023-08-21T08:39:17+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_workshop\\event\\submission_updated",
          "event_function": "\\src\\transformer\\events\\mod_workshop\\submission_updated"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=6",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "oh boy 2"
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
            "id": "http://127.0.0.1:8080/mod/workshop/view.php?id=36",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/workshop",
              "name": {
                "en": "What a workshop we doing boss"
              },
              "description": {
                "en": "the module workshop of the course"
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

### User clicked on a submission in a workshop
'\mod_workshop\event\submission_viewed' => 'mod_workshop\submission_viewed',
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
      "id": "http://127.0.0.1:8080/mod/workshop/submission.php?cmid=36&id=1",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/assessment",
        "name": {
          "en": "This is my submission"
        },
        "description": {
          "en": "the workshop assessable"
        }
      }
    },
    "timestamp": "2023-08-21T08:39:17+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_workshop\\event\\submission_viewed",
          "event_function": "\\src\\transformer\\events\\mod_workshop\\submission_viewed"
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
            "id": "http://127.0.0.1:8080/course/view.php?id=6",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/lms/course",
              "name": {
                "en": "oh boy 2"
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
            "id": "http://127.0.0.1:8080/mod/workshop/view.php?id=36",
            "definition": {
              "type": "http://vocab.xapi.fr/activities/workshop",
              "name": {
                "en": "What a workshop we doing boss"
              },
              "description": {
                "en": "the module workshop of the course"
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
