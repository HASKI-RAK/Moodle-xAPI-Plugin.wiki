# // Core.
### User looks at all badges of a course
'\core\event\badge_listing_viewed' => 'core\badge_listing_viewed',
Inside a course the clicks on "Badges" to view all available Badges. Event will only occur, if there is at least 1 Badge in a course.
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
      "id": "http://127.0.0.1:8080badges/view.php?type=2&id=2",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/page",
        "name": {
          "en": "list of badges"
        },
        "description": {
          "en": "Page that lists the available badges with their description"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-14T14:17:24+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\badge_listing_viewed",
          "event_function": "\\src\\transformer\\events\\core\\badge_listing_viewed"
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
### User looks at one of his badges
'\core\event\badge_viewed' => 'core\badge_viewed',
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
      "id": "http://127.0.0.1:8080/badges/badge.php?hash=d2f7c832f289e20090b42ce402ebf06ab59c7905",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/badge",
        "name": {
          "en": "A NEW Badge"
        },
        "description": {
          "en": "the badge awarded to celebrate achievements"
        }
      }
    },
    "timestamp": "2023-08-14T13:49:52+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\badge_viewed",
          "event_function": "\\src\\transformer\\events\\core\\badge_viewed"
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
### User looked at course category, see all courses and categories in it
'\core\event\course_category_viewed' => 'core\course_category_viewed',
I could not find the path, how a user can navigate to this url, other than directly typing it in. Admins can navigate to it. Site-Administration -> Manage courses -> settings on specific category, view... All users can generate this event thought.
Moodle-Url = http://localhost/course/index.php?categoryid=1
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
      "id": "http://127.0.0.1:8080/course/index.php?categoryid=1",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/category",
        "name": {
          "en": "course category Category 1"
        },
        "description": {
          "en": ""
        }
      }
    },
    "timestamp": "2023-08-14T14:25:37+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\course_category_viewed",
          "event_function": "\\src\\transformer\\events\\core\\course_category_viewed"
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
### User fullfills all requirements for completing the course
'\core\event\course_completed' => 'core\course_completed',
The Admin can create requirements that define, what is necessary to complete the course. Only if any requirements are defined and afterwards completed by users, this event will occur.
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
    "timestamp": "2023-08-14T14:54:16+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\course_completed",
          "event_function": "\\src\\transformer\\events\\core\\course_completed"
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

### User looked at course description
'\core\event\course_information_viewed' => 'core\course_information_viewed',
How to get here without direct link?
Moodle-Url = http://localhost/course/info.php?id=3 (courseId = 3)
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
      "id": "http://127.0.0.1:8080/course/info.php?id=2",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/page",
        "name": {
          "en": "course info for the course Kurs-1"
        },
        "description": {
          "en": ""
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-14T15:06:02+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\course_information_viewed",
          "event_function": "\\src\\transformer\\events\\core\\course_information_viewed"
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

### User or System updated an activity completion status
'\core\event\course_module_completion_updated' => 'core\course_module_completion_updated',
This event occurs by either clicking on the "Done"-Button or if the system changes the Status itself (on basis of activity settings)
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
      "id": "http://127.0.0.1:8080/mod/h5pactivity/view.php?id=4",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/lms/module",
        "name": {
          "en": "DefinitionDeklaration und AufrufeinerFunktion"
        },
        "description": {
          "en": "the module h5pactivity of the course"
        }
      }
    },
    "timestamp": "2023-08-11T11:37:54+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\course_module_completion_updated",
          "event_function": "\\src\\transformer\\events\\core\\course_module_completion_updated"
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

### User looked at all resources of a specific Course
'\core\event\course_resources_list_viewed' => 'core\course_resources_list_viewed',
Moodle-Url = http://localhost/course/resources.php?id=2 (courseId = 2)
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
      "id": "http://127.0.0.1:8080/course/resources.php?id=2",
      "definition": {
        "type": "http://vocab.xapi.fr/activities/resources",
        "name": {
          "en": "Kurs-1 resource list"
        },
        "description": {
          "en": "the resource list of the course"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/short-id": "kurs",
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-14T15:10:44+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\course_resources_list_viewed",
          "event_function": "\\src\\transformer\\events\\core\\course_resources_list_viewed"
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

### User searched for courses in the search bar
'\core\event\courses_searched' => 'core\courses_searched',
Moodle-Url = http://localhost/course/search.php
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
      "id": "http://127.0.0.1:8080/course/search.php?q=hello&areaids=core_course-course",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/page",
        "name": {
          "en": "list of courses"
        },
        "description": {
          "en": "the list of searched courses"
        }
      }
    },
    "timestamp": "2023-08-14T15:12:58+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\courses_searched",
          "event_function": "\\src\\transformer\\events\\core\\courses_searched"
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

### User looks at his Grades of a single Course
'\core\event\course_user_report_viewed' => 'core\course_user_report_viewed',
User clicks on his Avatar (top right), selects "Grades" and clicks on a course to see the Grades to a specific course.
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
      "id": "http://127.0.0.1:8080/course/user.php?mode=grade&id=3&user=7",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/user-profile",
        "name": {
          "en": "course user report"
        },
        "description": {
          "en": "the user report for the course"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-14T14:06:06+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\course_user_report_viewed",
          "event_function": "\\src\\transformer\\events\\core\\course_user_report_viewed"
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

### User clicked on a course
'\core\event\course_viewed' => 'core\course_viewed',
User clicked on any course.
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
    "timestamp": "2023-08-10T12:20:36+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\course_viewed",
          "event_function": "\\src\\transformer\\events\\core\\course_viewed"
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

### User clicked on "Dashboard"-Button
'\core\event\dashboard_viewed' => 'core\dashboard_viewed',
The Dashboard is always available in the Menubar.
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
      "id": "http://127.0.0.1:8080/my/?user=7",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/page",
        "name": {
          "en": "Dashboard"
        },
        "description": {
          "en": "customisable page for providing users with details of their progress and upcoming deadlines"
        }
      }
    },
    "timestamp": "2023-08-10T12:20:13+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\dashboard_viewed",
          "event_function": "\\src\\transformer\\events\\core\\dashboard_viewed"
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

### User reset his Dashboard back to default
'\core\event\dashboard_reset' => 'core\dashboard_reset',
The User is allowed to activate his Edit rights on the Dashboard-Page to reset his Dashboard back to default. 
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
      "id": "http://vocab.xapi.fr/verbs/reset",
      "display": {
        "en": "reset"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/my/?user=7",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/page",
        "name": {
          "en": "Dashboard"
        },
        "description": {
          "en": "customisable page for providing users with details of their progress and upcoming deadlines"
        }
      }
    },
    "timestamp": "2023-08-14T13:58:24+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\dashboard_reset",
          "event_function": "\\src\\transformer\\events\\core\\dashboard_reset"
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

### User sends a message to a Group 
'\core\event\group_message_sent' => 'core\group_message_sent',
For this to happen, a group has to be created by an Admin and additionaly the group messaging functionality has to be enabled for the desired groups.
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
      "id": "http://activitystrea.ms/schema/1.0/send",
      "display": {
        "en": "sent"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/message/index.php",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/chat-message",
        "name": {
          "en": "Message"
        },
        "description": {
          "en": "the message of the site messaging system"
        }
      }
    },
    "timestamp": "2023-08-16T09:58:57+01:00",
    "context": {
      "platform": "Moodle",
      "team": {
        "name": "The noobnoobs",
        "account": {
          "homePage": "http://127.0.0.1:8080/group/index.php?id=2&group=1",
          "name": "GroupAccount"
        },
        "objectType": "Group",
        "member": [
          {
            "name": "Dimitri Bigler",
            "account": {
              "homePage": "http://127.0.0.1:8080",
              "userId": "7"
            }
          },
          {
            "name": "bigler student",
            "account": {
              "homePage": "http://127.0.0.1:8080",
              "userId": "6"
            }
          },
          {
            "name": "Muster Student",
            "account": {
              "homePage": "http://127.0.0.1:8080",
              "userId": "5"
            }
          },
          {
            "name": "student studentski",
            "account": {
              "homePage": "http://127.0.0.1:8080",
              "userId": "4"
            }
          }
        ]
      },
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\group_message_sent",
          "event_function": "\\src\\transformer\\events\\core\\group_message_sent"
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

### User deleted a message
'\core\event\message_deleted' => 'core\message_deleted',
This event functions normal if a 1 to 1 private message gets deleted. But if a group message gets deleted this event will get sent for every member of the group (5 members = 5 events)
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
      "id": "http://127.0.0.1:8080/message/index.php",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/chat-message",
        "name": {
          "en": "Message"
        },
        "description": {
          "en": "the message of the site messaging system"
        }
      }
    },
    "timestamp": "2023-08-16T10:12:41+01:00",
    "context": {
      "platform": "Moodle",
      "team": {
        "name": "student studentski",
        "account": {
          "homePage": "http://127.0.0.1:8080",
          "userId": "4"
        }
      },
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\message_deleted",
          "event_function": "\\src\\transformer\\events\\core\\message_deleted"
        }
      },
      "contextActivities": {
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

### User sent a message to another User
'\core\event\message_sent' => 'core\message_sent',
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
      "id": "http://activitystrea.ms/schema/1.0/send",
      "display": {
        "en": "sent"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/message/index.php",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/chat-message",
        "name": {
          "en": "Message"
        },
        "description": {
          "en": "the message of the site messaging system"
        }
      }
    },
    "timestamp": "2023-08-16T09:27:50+01:00",
    "context": {
      "platform": "Moodle",
      "team": {
        "name": "Admin User",
        "account": {
          "homePage": "http://127.0.0.1:8080",
          "userId": "2"
        }
      },
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\message_sent",
          "event_function": "\\src\\transformer\\events\\core\\message_sent"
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

### User viewed a message that was sent to him
'\core\event\message_viewed' => 'core\message_viewed',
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
      "id": "http://127.0.0.1:8080/message/index.php",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/chat-message",
        "name": {
          "en": "Message"
        },
        "description": {
          "en": "the message of the site messaging system"
        }
      }
    },
    "timestamp": "2023-08-16T09:27:41+01:00",
    "context": {
      "platform": "Moodle",
      "team": {
        "name": "Admin User",
        "account": {
          "homePage": "http://127.0.0.1:8080",
          "userId": "2"
        }
      },
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\message_viewed",
          "event_function": "\\src\\transformer\\events\\core\\message_viewed"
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

### Admin created an assignment/lesson
'\core\event\grade_item_created' => 'core\grade_item_created',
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
      "id": "http://127.0.0.1:8080/grade/edit/tree/index.php?id=3",
      "definition": {
        "type": "http://www.tincanapi.co.uk/activitytypes/grade_classification",
        "name": {
          "en": "Open Assignment important"
        },
        "description": {
          "en": ""
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-16T10:04:47+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\grade_item_created",
          "event_function": "\\src\\transformer\\events\\core\\grade_item_created"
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

### Admin updated an Assignment/Lesson
'\core\event\grade_item_updated' => 'core\grade_item_updated',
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
      "id": "http://127.0.0.1:8080/grade/edit/tree/index.php?id=3",
      "definition": {
        "type": "http://www.tincanapi.co.uk/activitytypes/grade_classification",
        "name": {
          "en": "Open Assignment maybe not that important"
        },
        "description": {
          "en": ""
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-16T10:06:03+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\grade_item_updated",
          "event_function": "\\src\\transformer\\events\\core\\grade_item_updated"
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

### Admin added a User to a Group
'\core\event\group_member_added' => 'core\group_member_added',
To create a Group. Participants, dropdown select "Groups", crate a gorup and add members.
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
        "en": "has been added in"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/group/members.php?group=1",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/group",
        "name": {
          "en": "The noobnoobs"
        },
        "description": {
          "en": "the group of users"
        }
      }
    },
    "timestamp": "2023-08-16T09:35:01+01:00",
    "context": {
      "platform": "Moodle",
      "instructor": {
        "name": "Admin User",
        "account": {
          "homePage": "http://127.0.0.1:8080",
          "userId": "2"
        }
      },
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\group_member_added",
          "event_function": "\\src\\transformer\\events\\core\\group_member_added"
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

### Admin removed a User from a group
'\core\event\group_member_removed' => 'core\group_member_removed',
In the Tab "Participants" you can select "Group" and remove Users from a selected Group.
```
{
    "actor": {
      "name": "student studentski",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "3"
      }
    },
    "verb": {
      "id": "http://activitystrea.ms/schema/1.0/remove",
      "display": {
        "en": "has been removed from"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/group/members.php?group=1",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/group",
        "name": {
          "en": "The noobnoobs"
        },
        "description": {
          "en": "the group of users"
        }
      }
    },
    "timestamp": "2023-08-16T09:37:29+01:00",
    "context": {
      "platform": "Moodle",
      "instructor": {
        "name": "Admin User",
        "account": {
          "homePage": "http://127.0.0.1:8080",
          "userId": "2"
        }
      },
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\group_member_removed",
          "event_function": "\\src\\transformer\\events\\core\\group_member_removed"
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

### Could not reproduce (SMTP needed?)
'\core\event\notification_sent' => 'core\notification_sent',

### User viewed his notifications
'\core\event\notification_viewed' => 'core\notification_viewed',
At top the user can click on the Notification-Icon and click on any Notification to get to the Notification-Page.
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
      "id": "http://127.0.0.1:8080/message/output/popup/notifications.php?notificationid=108",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/alert",
        "name": {
          "en": "Kurs-1 content change"
        },
        "description": {
          "en": "the notification of an activity"
        }
      }
    },
    "timestamp": "2023-08-16T11:43:38+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\notification_viewed",
          "event_function": "\\src\\transformer\\events\\core\\notification_viewed"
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
### User viewed his recent Activity in a course
'\core\event\recent_activity_viewed' => 'core\recent_activity_viewed',
Moodle-Url = http://localhost/course/recent.php?id=2 (courseId = 2)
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
      "id": "http://127.0.0.1:8080/course/recent.php?id=2",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/page",
        "name": {
          "en": "Kurs-1 recent activity"
        },
        "description": {
          "en": "the recent modules used in the course"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-16T13:34:11+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\recent_activity_viewed",
          "event_function": "\\src\\transformer\\events\\core\\recent_activity_viewed"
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
### Admin enrolled a User in a course and assigned a Role (student, teacher...)
'\core\event\role_assigned' => 'core\role_assigned',
This event is tightly tied to core\event\user_enrolment_created
```
 {
    "actor": {
      "name": "bigler student",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "6"
      }
    },
    "verb": {
      "id": "http://activitystrea.ms/schema/1.0/assign",
      "display": {
        "en": "has been assigned"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/admin/roles/define.php?action=view&roleid=5",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/role",
        "name": {
          "en": "student role"
        },
        "description": {
          "en": "the role assigned to the user in the course"
        }
      }
    },
    "timestamp": "2023-08-14T10:24:04+01:00",
    "context": {
      "platform": "Moodle",
      "instructor": {
        "name": "Admin User",
        "account": {
          "homePage": "http://127.0.0.1:8080",
          "userId": "2"
        }
      },
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\role_assigned",
          "event_function": "\\src\\transformer\\events\\core\\role_assigned"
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

### Admin removed a Role from a User
'\core\event\role_unassigned' => 'core\role_unassigned',
```
{
    "actor": {
      "name": "student studentski",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "4"
      }
    },
    "verb": {
      "id": "http://id.tincanapi.com/verb/unregistered",
      "display": {
        "en": "has been unassigned"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/admin/roles/define.php?action=view&roleid=5",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/role",
        "name": {
          "en": "student role"
        },
        "description": {
          "en": "the role assigned to the user in the course"
        }
      }
    },
    "timestamp": "2023-08-16T13:04:52+01:00",
    "context": {
      "platform": "Moodle",
      "instructor": {
        "name": "Admin User",
        "account": {
          "homePage": "http://127.0.0.1:8080",
          "userId": "2"
        }
      },
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\role_unassigned",
          "event_function": "\\src\\transformer\\events\\core\\role_unassigned"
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
### Admin changes an existing Role (pretty rare)
'\core\event\role_updated' => 'core\role_updated',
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
      "id": "http://127.0.0.1:8080/admin/roles/define.php?action=view&roleid=3",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/role",
        "name": {
          "en": "editingteacher role"
        },
        "description": {
          "en": "the role assigned to the user in the course"
        }
      }
    },
    "timestamp": "2023-08-16T13:50:43+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\role_updated",
          "event_function": "\\src\\transformer\\events\\core\\role_updated"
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
### User used the Search functionality (Global search has to be active)
'\core\event\search_results_viewed' => 'core\search_results_viewed',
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
      "id": "http://127.0.0.1:8080/search/index.php?q=hello",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/page",
        "name": {
          "en": "search results"
        },
        "description": {
          "en": "the results of the searched query"
        }
      }
    },
    "timestamp": "2023-08-16T13:53:10+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\search_results_viewed",
          "event_function": "\\src\\transformer\\events\\core\\search_results_viewed"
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

### Admin created a new User
'\core\event\user_created' => 'core\user_created',
```
{
    "actor": {
      "name": "Chelisey Tragedeigh",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "8"
      }
    },
    "verb": {
      "id": "http://adlnet.gov/expapi/verbs/registered",
      "display": {
        "en": "registered to"
      }
    },
    "object": {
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
    "timestamp": "2023-08-16T13:56:43+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\user_created",
          "event_function": "\\src\\transformer\\events\\core\\user_created"
        }
      },
      "contextActivities": {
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

### Admin deleted an existing User
'\core\event\user_deleted' => 'core\user_deleted',
```
{
    "actor": {
      "name": "Chelisey Tragedeigh",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "8"
      }
    },
    "verb": {
      "id": "http://id.tincanapi.com/verb/unregistered",
      "display": {
        "en": "unregistered from"
      }
    },
    "object": {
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
    "timestamp": "2023-08-16T13:57:39+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\user_deleted",
          "event_function": "\\src\\transformer\\events\\core\\user_deleted"
        }
      },
      "contextActivities": {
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

### Admin enrolled a User in a course (Statement without Role)
'\core\event\user_enrolment_created' => 'core\user_enrolment_created',
This event holds only the event, that a user got enrolled in a course, but not the Role.
```
{
    "actor": {
      "name": "bigler student",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "6"
      }
    },
    "verb": {
      "id": "http://adlnet.gov/expapi/verbs/registered",
      "display": {
        "en": "enrolled to"
      }
    },
    "object": {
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
    "timestamp": "2023-08-14T10:24:04+01:00",
    "context": {
      "platform": "Moodle",
      "instructor": {
        "name": "Admin User",
        "account": {
          "homePage": "http://127.0.0.1:8080",
          "userId": "2"
        }
      },
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\user_enrolment_created",
          "event_function": "\\src\\transformer\\events\\core\\user_enrolment_created"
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

### Admin unenrolled a User
'\core\event\user_enrolment_deleted' => 'core\user_enrolment_deleted',
In the "Participants" Tab an Admin can "delete" users to unenrol them from the course.
```
{
    "actor": {
      "name": "student studentski",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "4"
      }
    },
    "verb": {
      "id": "http://adlnet.gov/expapi/verbs/unregistered",
      "display": {
        "en": "unenrolled from"
      }
    },
    "object": {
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
    "timestamp": "2023-08-16T13:04:52+01:00",
    "context": {
      "platform": "Moodle",
      "instructor": {
        "name": "Admin User",
        "account": {
          "homePage": "http://127.0.0.1:8080",
          "userId": "2"
        }
      },
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\user_enrolment_deleted",
          "event_function": "\\src\\transformer\\events\\core\\user_enrolment_deleted"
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

### Admin changed the Enrolment details of a user
'\core\event\user_enrolment_updated' => 'core\user_enrolment_updated',
In the "Participants" Tab the admin can change details about the enrolment, enrolment end-date for example. 
```
{
    "actor": {
      "name": "student studentski",
      "account": {
        "homePage": "http://127.0.0.1:8080",
        "userId": "3"
      }
    },
    "verb": {
      "id": "http://activitystrea.ms/schema/1.0/update",
      "display": {
        "en": "updated enrollment to"
      }
    },
    "object": {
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
    "timestamp": "2023-08-16T13:09:18+01:00",
    "context": {
      "platform": "Moodle",
      "instructor": {
        "name": "Admin User",
        "account": {
          "homePage": "http://127.0.0.1:8080",
          "userId": "2"
        }
      },
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\user_enrolment_updated",
          "event_function": "\\src\\transformer\\events\\core\\user_enrolment_updated"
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

### User clicked on "Participants" inside a course
'\core\event\user_list_viewed' => 'core\user_list_viewed',
moodle-url = http://localhost/user/index.php?id=2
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
      "id": "http://127.0.0.1:8080/user/index.php?id=2",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/page",
        "name": {
          "en": "list of users"
        },
        "description": {
          "en": "the list of users of the course 2"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-10T12:52:18+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\user_list_viewed",
          "event_function": "\\src\\transformer\\events\\core\\user_list_viewed"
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

### User logged in
'\core\event\user_loggedin' => 'core\user_loggedin',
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
      "id": "https://brindlewaye.com/xAPITerms/verbs/loggedin/",
      "display": {
        "en": "logged into"
      }
    },
    "object": {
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
    "timestamp": "2023-08-10T12:00:10+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\user_loggedin",
          "event_function": "\\src\\transformer\\events\\core\\user_loggedin"
        }
      },
      "contextActivities": {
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
  
### User Logged out
'\core\event\user_loggedout' => 'core\user_loggedout',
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
      "id": "https://brindlewaye.com/xAPITerms/verbs/loggedout/",
      "display": {
        "en": "logged out of"
      }
    },
    "object": {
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
    "timestamp": "2023-08-10T12:20:06+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\user_loggedout",
          "event_function": "\\src\\transformer\\events\\core\\user_loggedout"
        }
      },
      "contextActivities": {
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

### User viewed own or another User Profile
'\core\event\user_profile_viewed' => 'core\user_profile_viewed',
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
      "id": "http://127.0.0.1:8080/user/profile.php?id=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/user-profile",
        "name": {
          "en": "profile of Admin User"
        },
        "description": {
          "en": "The profile page of the actor"
        },
        "extensions": {
          "https://moodle.org/xapi/extensions/user_id": "2"
        }
      }
    },
    "timestamp": "2023-08-11T11:37:12+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\user_profile_viewed",
          "event_function": "\\src\\transformer\\events\\core\\user_profile_viewed"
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

### Admin updated User information
'\core\event\user_updated' => 'core\user_updated',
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
      "id": "http://127.0.0.1:8080/user/profile.php?id=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/user-profile",
        "name": {
          "en": "profile of Admin User"
        },
        "description": {
          "en": "The profile page of the actor"
        },
        "extensions": {
          "https://moodle.org/xapi/extensions/user_id": "2"
        }
      }
    },
    "timestamp": "2023-08-16T13:58:57+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\core\\event\\user_updated",
          "event_function": "\\src\\transformer\\events\\core\\user_updated"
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
