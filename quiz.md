# // Quiz.

### User did not submit his quiz answers
'\mod_quiz\event\attempt_abandoned' => 'mod_quiz\attempt_submitted\handler',
In a quiz it is not possible for the User to actively click on "abondon" quiz. A Quiz will only get abondened, if the quiz had some restriction that closes the answers. For example a closing time for the activity.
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
      "id": "http://adlnet.gov/expapi/verbs/completed",
      "display": {
        "en": "completed"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/quiz/attempt.php?attempt=9&cmid=26",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/attempt",
        "name": {
          "en": "attempt"
        },
        "description": {
          "en": "the attempt 9 of the quiz has been abandoned"
        }
      }
    },
    "timestamp": "2023-08-18T11:45:29+01:00",
    "result": {
      "score": {
        "raw": 6.5,
        "min": 0,
        "max": 10,
        "scaled": 0.65000000000000002
      },
      "completion": false,
      "success": true
    },
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_quiz\\event\\attempt_abandoned",
          "event_function": "\\src\\transformer\\events\\mod_quiz\\attempt_submitted\\handler"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/quiz/view.php?id=26",
            "definition": {
              "type": "http://adlnet.gov/expapi/activities/assessment",
              "name": {
                "en": "Quiz about HASKI"
              },
              "description": {
                "en": "the module quiz of the course"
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

### User began the quiz
'\mod_quiz\event\attempt_started' => 'mod_quiz\attempt_started',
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
      "id": "http://activitystrea.ms/schema/1.0/start",
      "display": {
        "en": "started"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/quiz/attempt.php?attempt=1&cmid=26",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/attempt",
        "name": {
          "en": "attempt"
        },
        "description": {
          "en": "the attempt 1 of the quiz has been inprogress"
        }
      }
    },
    "timestamp": "2023-08-18T08:24:11+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_quiz\\event\\attempt_started",
          "event_function": "\\src\\transformer\\events\\mod_quiz\\attempt_started"
        }
      },
      "contextActivities": {
        "other": [
          {
            "id": "http://127.0.0.1:8080/mod/quiz/view.php?id=26",
            "definition": {
              "type": "http://adlnet.gov/expapi/activities/assessment",
              "name": {
                "en": "Quiz about HASKI"
              },
              "description": {
                "en": "the module quiz of the course"
              }
            }
          }
        ],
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

### User reviewed his answers, where they true of false
'\mod_quiz\event\attempt_reviewed' => 'mod_quiz\attempt_reviewed',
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
      "id": "http://id.tincanapi.com/verb/reviewed",
      "display": {
        "en": "reviewed"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/quiz/review.php?attempt=4",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/attempt",
        "name": {
          "en": "attempt"
        },
        "description": {
          "en": "review of the attempt 4 of the quiz 1"
        }
      }
    },
    "timestamp": "2023-08-18T11:08:07+01:00",
    "context": {
      "instructor": {
        "name": "Dimitri Bigler",
        "account": {
          "homePage": "http://127.0.0.1:8080",
          "userId": "7"
        }
      },
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_quiz\\event\\attempt_reviewed",
          "event_function": "\\src\\transformer\\events\\mod_quiz\\attempt_reviewed"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/quiz/view.php?id=26",
            "definition": {
              "type": "http://adlnet.gov/expapi/activities/assessment",
              "name": {
                "en": "Quiz about HASKI"
              },
              "description": {
                "en": "the module quiz of the course"
              }
            }
          },
          {
            "id": "http://127.0.0.1:8080/mod/quiz/attempt.php?attempt=4&cmid=26",
            "definition": {
              "type": "http://adlnet.gov/expapi/activities/attempt",
              "name": {
                "en": "attempt"
              },
              "description": {
                "en": "the attempt 4 of the quiz has been finished"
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

### User submitted his quiz answers (1 Event per Quiz Answer)
'\mod_quiz\event\attempt_submitted' => 'mod_quiz\attempt_submitted\handler',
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
      "id": "http://adlnet.gov/expapi/verbs/completed",
      "display": {
        "en": "completed"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/quiz/attempt.php?attempt=4&cmid=26",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/attempt",
        "name": {
          "en": "attempt"
        },
        "description": {
          "en": "the attempt 4 of the quiz has been finished"
        }
      }
    },
    "timestamp": "2023-08-18T11:08:07+01:00",
    "result": {
      "score": {
        "raw": 0,
        "min": 0,
        "max": 10,
        "scaled": 0
      },
      "completion": true,
      "success": true,
      "duration": "PT13S"
    },
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_quiz\\event\\attempt_submitted",
          "event_function": "\\src\\transformer\\events\\mod_quiz\\attempt_submitted\\handler"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/quiz/view.php?id=26",
            "definition": {
              "type": "http://adlnet.gov/expapi/activities/assessment",
              "name": {
                "en": "Quiz about HASKI"
              },
              "description": {
                "en": "the module quiz of the course"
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

### User answered all quiz questions and got to the quiz summary
'\mod_quiz\event\attempt_summary_viewed' => 'mod_quiz\attempt_summary_viewed',
Right before submitting the answers the user gets a Quiz summary page. 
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
      "id": "http://127.0.0.1:8080/mod/quiz/summary.php?attempt=1",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/review",
        "name": {
          "en": "attempt summary"
        },
        "description": {
          "en": "summary of the attempt 1 of the quiz 1"
        }
      }
    },
    "timestamp": "2023-08-18T08:30:34+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_quiz\\event\\attempt_summary_viewed",
          "event_function": "\\src\\transformer\\events\\mod_quiz\\attempt_summary_viewed"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/quiz/view.php?id=26",
            "definition": {
              "type": "http://adlnet.gov/expapi/activities/assessment",
              "name": {
                "en": "Quiz about HASKI"
              },
              "description": {
                "en": "the module quiz of the course"
              }
            }
          },
          {
            "id": "http://127.0.0.1:8080/mod/quiz/attempt.php?attempt=1&cmid=26",
            "definition": {
              "type": "http://adlnet.gov/expapi/activities/attempt",
              "name": {
                "en": "attempt"
              },
              "description": {
                "en": "the attempt 1 of the quiz has been inprogress"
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

### User is in the quiz activity 
'\mod_quiz\event\attempt_viewed' => 'mod_quiz\attempt_viewed',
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
      "id": "http://127.0.0.1:8080/mod/quiz/attempt.php?attempt=1&cmid=26",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/attempt",
        "name": {
          "en": "attempt"
        },
        "description": {
          "en": "the attempt 1 of the quiz has been inprogress"
        }
      }
    },
    "timestamp": "2023-08-18T08:27:09+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_quiz\\event\\attempt_viewed",
          "event_function": "\\src\\transformer\\events\\mod_quiz\\attempt_viewed"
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
          },
          {
            "id": "http://127.0.0.1:8080/mod/quiz/view.php?id=26",
            "definition": {
              "type": "http://adlnet.gov/expapi/activities/assessment",
              "name": {
                "en": "Quiz about HASKI"
              },
              "description": {
                "en": "the module quiz of the course"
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

### User viewed instance-list of quiz activity in a course
'\mod_quiz\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',
I could not find the path how to find the list view, only the direct moodle url (with the help of moodle github code search) Moodle-Url = (http://localhost/mod/quiz/index.php?id=2) (courseId = 2)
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
      "id": "http://127.0.0.1:8080/mod/quiz/index.php?id=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/collection-simple",
        "name": {
          "en": "list of module instances"
        },
        "description": {
          "en": "list of instances for the course module quiz"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-18T11:49:11+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_quiz\\event\\course_module_instance_list_viewed",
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

### User clicked on quiz activity inside a course
'\mod_quiz\event\course_module_viewed' => 'mod_quiz\course_module_viewed',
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
      "id": "http://127.0.0.1:8080/mod/quiz/view.php?id=26",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/assessment",
        "name": {
          "en": "Quiz about HASKI"
        },
        "description": {
          "en": "the module quiz of the course"
        }
      }
    },
    "timestamp": "2023-08-18T08:22:18+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_quiz\\event\\course_module_viewed",
          "event_function": "\\src\\transformer\\events\\mod_quiz\\course_module_viewed"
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
  }
```