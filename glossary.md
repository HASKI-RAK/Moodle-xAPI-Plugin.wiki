# // Glossary.

### User looked at a list with all glossaries in a course
'\mod_glossary\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',
I could not find the path how to find the list view, only the direct moodle url (with the help of moodle github code search) 
Moodle-Url =(http://localhost/mod/glossary/index.php?id=2) (courseId = 2)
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
      "id": "http://127.0.0.1:8080/mod/glossary/index.php?id=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/collection-simple",
        "name": {
          "en": "list of module instances"
        },
        "description": {
          "en": "list of instances for the course module glossary"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-17T08:55:48+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_glossary\\event\\course_module_instance_list_viewed",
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

### User clicked on glossary-activity
'\mod_glossary\event\course_module_viewed' => 'mod_glossary\course_module_viewed',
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
      "id": "http://127.0.0.1:8080/mod/glossary/view.php?id=22",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/collection",
        "name": {
          "en": "Ultimate Global Glossary"
        },
        "description": {
          "en": "the module glossary of the course"
        }
      }
    },
    "timestamp": "2023-08-17T08:44:25+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_glossary\\event\\course_module_viewed",
          "event_function": "\\src\\transformer\\events\\mod_glossary\\course_module_viewed"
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

### User commented on an entry (has to be enabled)
'\mod_glossary\event\comment_created' => 'mod_glossary\comment_created',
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
      "id": "http://127.0.0.1:8080/mod/glossaryview.php?id=22",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/comment",
        "name": {
          "en": "comment in glossary_entry"
        },
        "description": {
          "en": "the comment to the activity"
        }
      }
    },
    "timestamp": "2023-08-17T08:51:37+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_glossary\\event\\comment_created",
          "event_function": "\\src\\transformer\\events\\mod_glossary\\comment_created"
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
            "id": "http://127.0.0.1:8080/mod/glossary/view.php?id=22",
            "definition": {
              "type": "http://activitystrea.ms/schema/1.0/collection",
              "name": {
                "en": "Ultimate Global Glossary"
              },
              "description": {
                "en": "the module glossary of the course"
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

### User deleted his comment on an entry (has to be enabled)
'\mod_glossary\event\comment_deleted' => 'mod_glossary\comment_deleted',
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
      "id": "http://127.0.0.1:8080/mod/glossaryview.php?id=22",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/comment",
        "name": {
          "en": "comment in comment id: 8"
        },
        "description": {
          "en": "deleted"
        }
      }
    },
    "timestamp": "2023-08-17T08:52:18+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_glossary\\event\\comment_deleted",
          "event_function": "\\src\\transformer\\events\\mod_glossary\\comment_deleted"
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
            "id": "http://127.0.0.1:8080/mod/glossary/view.php?id=22",
            "definition": {
              "type": "http://activitystrea.ms/schema/1.0/collection",
              "name": {
                "en": "Ultimate Global Glossary"
              },
              "description": {
                "en": "the module glossary of the course"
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

### User added an entry
'\mod_glossary\event\entry_created' => 'mod_glossary\entry_created',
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
      "id": "http://127.0.0.1:8080/mod/glossary/view.php?id=22&mode=entry&hook=1",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/vocabulary-word",
        "name": {
          "en": "Global"
        },
        "description": {
          "en": "the entry of the glossary"
        }
      }
    },
    "timestamp": "2023-08-17T08:45:04+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_glossary\\event\\entry_created",
          "event_function": "\\src\\transformer\\events\\mod_glossary\\entry_created"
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
            "id": "http://127.0.0.1:8080/mod/glossary/view.php?id=22",
            "definition": {
              "type": "http://activitystrea.ms/schema/1.0/collection",
              "name": {
                "en": "Ultimate Global Glossary"
              },
              "description": {
                "en": "the module glossary of the course"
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

### User deleted an entry
'\mod_glossary\event\entry_deleted' => 'mod_glossary\entry_deleted',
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
      "id": "http://127.0.0.1:8080/mod/glossary/view.php?id=22&mode=entry&hook=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/vocabulary-word",
        "name": {
          "en": "glossary entry id: 2"
        },
        "description": {
          "en": "deleted"
        }
      }
    },
    "timestamp": "2023-08-17T08:53:35+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_glossary\\event\\entry_deleted",
          "event_function": "\\src\\transformer\\events\\mod_glossary\\entry_deleted"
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
            "id": "http://127.0.0.1:8080/mod/glossary/view.php?id=22",
            "definition": {
              "type": "http://activitystrea.ms/schema/1.0/collection",
              "name": {
                "en": "Ultimate Global Glossary"
              },
              "description": {
                "en": "the module glossary of the course"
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

### User updated an entry
'\mod_glossary\event\entry_updated' => 'mod_glossary\entry_updated',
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
      "id": "http://127.0.0.1:8080/mod/glossary/view.php?id=22&mode=entry&hook=1",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/vocabulary-word",
        "name": {
          "en": "Global"
        },
        "description": {
          "en": "the entry of the glossary"
        }
      }
    },
    "timestamp": "2023-08-17T08:47:24+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_glossary\\event\\entry_updated",
          "event_function": "\\src\\transformer\\events\\mod_glossary\\entry_updated"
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
            "id": "http://127.0.0.1:8080/mod/glossary/view.php?id=22",
            "definition": {
              "type": "http://activitystrea.ms/schema/1.0/collection",
              "name": {
                "en": "Ultimate Global Glossary"
              },
              "description": {
                "en": "the module glossary of the course"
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

### User opened a entry (small chain-symbol)
'\mod_glossary\event\entry_viewed' => 'mod_glossary\entry_viewed',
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
      "id": "http://127.0.0.1:8080/mod/glossary/view.php?id=22&mode=entry&hook=1",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/vocabulary-word",
        "name": {
          "en": "Global"
        },
        "description": {
          "en": "the entry of the glossary"
        }
      }
    },
    "timestamp": "2023-08-17T08:57:46+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_glossary\\event\\entry_viewed",
          "event_function": "\\src\\transformer\\events\\mod_glossary\\entry_viewed"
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
            "id": "http://127.0.0.1:8080/mod/glossary/view.php?id=22",
            "definition": {
              "type": "http://activitystrea.ms/schema/1.0/collection",
              "name": {
                "en": "Ultimate Global Glossary"
              },
              "description": {
                "en": "the module glossary of the course"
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