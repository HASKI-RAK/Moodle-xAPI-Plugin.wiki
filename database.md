# // Database.

### User commented a database entry (has to be allowed)
'\mod_data\event\comment_created' => 'mod_data\comment_created',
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
      "id": "http://127.0.0.1:8080/mod/dataview.php?id=20",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/comment",
        "name": {
          "en": "comment in database_entry"
        },
        "description": {
          "en": "the comment to the activity"
        }
      }
    },
    "timestamp": "2023-08-16T14:49:11+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_data\\event\\comment_created",
          "event_function": "\\src\\transformer\\events\\mod_data\\comment_created"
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
            "id": "http://127.0.0.1:8080/mod/data/view.php?id=20",
            "definition": {
              "type": "http://activitystrea.ms/schema/1.0/collection",
              "name": {
                "en": "What is a moodle DB?"
              },
              "description": {
                "en": "the module data of the course"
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

### User deleted a comment
'\mod_data\event\comment_deleted' => 'mod_data\comment_deleted',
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
      "id": "http://127.0.0.1:8080/mod/dataview.php?id=20",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/comment",
        "name": {
          "en": "comment in comment id: 7"
        },
        "description": {
          "en": "deleted"
        }
      }
    },
    "timestamp": "2023-08-16T14:50:55+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_data\\event\\comment_deleted",
          "event_function": "\\src\\transformer\\events\\mod_data\\comment_deleted"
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
            "id": "http://127.0.0.1:8080/mod/data/view.php?id=20",
            "definition": {
              "type": "http://activitystrea.ms/schema/1.0/collection",
              "name": {
                "en": "What is a moodle DB?"
              },
              "description": {
                "en": "the module data of the course"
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

### User looked at a list with all database-activities of a course
'\mod_data\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',
I could not find the path how to find the list view, only the direct moodle url (with the help of moodle github code search)
Moodle-Url = http://localhost/mod/data/index.php?id=2 (courseId = 2)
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
      "id": "http://127.0.0.1:8080/mod/data/index.php?id=4",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/collection-simple",
        "name": {
          "en": "list of module instances"
        },
        "description": {
          "en": "list of instances for the course module data"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-16T14:38:00+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_data\\event\\course_module_instance_list_viewed",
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

### User clicked on database-activity
'\mod_data\event\course_module_viewed' => 'mod_data\course_module_viewed',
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
      "id": "http://127.0.0.1:8080/mod/data/view.php?id=20",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/collection",
        "name": {
          "en": "What is a moodle DB?"
        },
        "description": {
          "en": "the module data of the course"
        }
      }
    },
    "timestamp": "2023-08-16T14:39:50+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_data\\event\\course_module_viewed",
          "event_function": "\\src\\transformer\\events\\mod_data\\course_module_viewed"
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

### User created a database entry
'\mod_data\event\record_created' => 'mod_data\record_created',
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
      "id": "http://127.0.0.1:8080/mod/data/view.php?d=1&rid=1",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/article",
        "name": {
          "en": "Database record"
        },
        "description": {
          "en": "the record of the database"
        }
      }
    },
    "timestamp": "2023-08-16T14:40:53+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_data\\event\\record_created",
          "event_function": "\\src\\transformer\\events\\mod_data\\record_created"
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
            "id": "http://127.0.0.1:8080/mod/data/view.php?id=20",
            "definition": {
              "type": "http://activitystrea.ms/schema/1.0/collection",
              "name": {
                "en": "What is a moodle DB?"
              },
              "description": {
                "en": "the module data of the course"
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

### User deleted a database entry
'\mod_data\event\record_deleted' => 'mod_data\record_deleted',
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
      "id": "http://127.0.0.1:8080/mod/data/view.php?d=2&rid=1",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/article",
        "name": {
          "en": "Database record"
        },
        "description": {
          "en": "the record of the database"
        }
      }
    },
    "timestamp": "2023-08-16T14:43:37+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_data\\event\\record_deleted",
          "event_function": "\\src\\transformer\\events\\mod_data\\record_deleted"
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
            "id": "http://127.0.0.1:8080/mod/data/view.php?id=20",
            "definition": {
              "type": "http://activitystrea.ms/schema/1.0/collection",
              "name": {
                "en": "What is a moodle DB?"
              },
              "description": {
                "en": "the module data of the course"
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

### User updated a database entry
'\mod_data\event\record_updated' => 'mod_data\record_updated',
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
      "id": "http://127.0.0.1:8080/mod/data/view.php?d=1&rid=1",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/article",
        "name": {
          "en": "Database record"
        },
        "description": {
          "en": "the record of the database"
        }
      }
    },
    "timestamp": "2023-08-16T14:43:46+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_data\\event\\record_updated",
          "event_function": "\\src\\transformer\\events\\mod_data\\record_updated"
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
            "id": "http://127.0.0.1:8080/mod/data/view.php?id=20",
            "definition": {
              "type": "http://activitystrea.ms/schema/1.0/collection",
              "name": {
                "en": "What is a moodle DB?"
              },
              "description": {
                "en": "the module data of the course"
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
  