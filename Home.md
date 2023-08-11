
In the following i want to describe all implemented Moodle events in this Plugin.
It begins with a small 
* **Heading**, followed by the 
* **Moodle-Event**, a short 
* **description** how the event is generated with a 
* **Moodle-Url** and lastly with the resulting
* **xAPI-Statement**. 

// Core.

'\core\event\badge_listing_viewed' => 'core\badge_listing_viewed',

'\core\event\badge_viewed' => 'core\badge_viewed',

'\core\event\course_category_viewed' => 'core\course_category_viewed',

'\core\event\course_completed' => 'core\course_completed',

'\core\event\course_information_viewed' => 'core\course_information_viewed',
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


'\core\event\course_resources_list_viewed' => 'core\course_resources_list_viewed',

'\core\event\courses_searched' => 'core\courses_searched',

'\core\event\course_user_report_viewed' => 'core\course_user_report_viewed',
### User clicked on a course
'\core\event\course_viewed' => 'core\course_viewed',
User clicked on any course from the "My courses"-Page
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


'\core\event\dashboard_reset' => 'core\dashboard_reset',

'\core\event\group_message_sent' => 'core\group_message_sent',

'\core\event\message_deleted' => 'core\message_deleted',

'\core\event\message_sent' => 'core\message_sent',

'\core\event\message_viewed' => 'core\message_viewed',

'\core\event\grade_item_created' => 'core\grade_item_created',

'\core\event\grade_item_updated' => 'core\grade_item_updated',

'\core\event\group_member_added' => 'core\group_member_added',

'\core\event\group_member_removed' => 'core\group_member_removed',

'\core\event\notification_sent' => 'core\notification_sent',

'\core\event\notification_viewed' => 'core\notification_viewed',

'\core\event\recent_activity_viewed' => 'core\recent_activity_viewed',

'\core\event\role_assigned' => 'core\role_assigned',

'\core\event\role_unassigned' => 'core\role_unassigned',

'\core\event\role_updated' => 'core\role_updated',

'\core\event\search_results_viewed' => 'core\search_results_viewed',

'\core\event\user_created' => 'core\user_created',

'\core\event\user_deleted' => 'core\user_deleted',

'\core\event\user_enrolment_created' => 'core\user_enrolment_created',

'\core\event\user_enrolment_deleted' => 'core\user_enrolment_deleted',

'\core\event\user_enrolment_updated' => 'core\user_enrolment_updated',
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

'\core\event\user_updated' => 'core\user_updated',

  

// Assign.

'\mod_assign\event\assessable_submitted' => 'mod_assign\assignment_submitted',
### User viewed instance-list of assign activity in a course
'\mod_assign\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',
I could not find the path how to find the list view, only the direct moodle url (with the help of moodle github code search) 
Moodle-Url = (http://localhost/mod/assign/index.php?id=2) (courseId = 2)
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
      "id": "http://127.0.0.1:8080/mod/assign/index.php?id=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/collection-simple",
        "name": {
          "en": "list of module instances"
        },
        "description": {
          "en": "list of instances for the course module assign"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-11T13:16:32+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_assign\\event\\course_module_instance_list_viewed",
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
'\mod_assign\event\course_module_viewed' => 'mod_assign\course_module_viewed',

'\mod_assign\event\feedback_viewed' => 'mod_assign\feedback_viewed',

'\mod_assign\event\remove_submission_form_viewed' => 'mod_assign\remove_submission_form_viewed',

'\mod_assign\event\submission_confirmation_form_viewed' => 'mod_assign\submission_confirmation_form_viewed',

'\mod_assign\event\submission_duplicated' => 'mod_assign\submission_duplicated',

'\mod_assign\event\submission_form_viewed' => 'mod_assign\submission_form_viewed',

'\mod_assign\event\submission_graded' => 'mod_assign\assignment_graded',

'\mod_assign\event\submission_status_viewed' => 'mod_assign\submission_status_viewed',

'\mod_assign\event\submission_viewed' => 'mod_assign\submission_viewed',

  

// Assign submission comments.

'\assignsubmission_comments\event\comment_created' => 'assignsubmission_comments\comment_created',

'\assignsubmission_comments\event\comment_deleted' => 'assignsubmission_comments\comment_deleted',

  

// Assign submission file.

'\assignsubmission_file\event\assessable_uploaded' => 'assignsubmission_file\assessable_uploaded',

'\assignsubmission_file\event\submission_created' => 'assignsubmission_file\submission_created',

'\assignsubmission_file\event\submission_updated' => 'assignsubmission_file\submission_updated',

  

// Assign submission online text.

'\assignsubmission_onlinetext\event\assessable_uploaded' => 'assignsubmission_onlinetext\assessable_uploaded',

'\assignsubmission_onlinetext\event\submission_created' => 'assignsubmission_onlinetext\submission_created',

'\assignsubmission_onlinetext\event\submission_updated' => 'assignsubmission_onlinetext\submission_updated',

  

// Attendance. https://moodle.org/plugins/mod_attendance
### Plugin not in use yet / Maybe later
'\mod_attendance\event\attendance_taken_by_student' => 'mod_attendance\attendance_taken_by_student',
'\mod_attendance\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',
'\mod_attendance\event\session_report_viewed' => 'mod_attendance\session_report_viewed',

  

// Bigbluebutton. https://moodle.org/plugins/mod_bigbluebuttonbn
### Plugin not in use yet / Maybe later
'\mod_bigbluebuttonbn\event\activity_viewed' => 'mod_bigbluebuttonbn\activity_viewed',
'\mod_bigbluebuttonbn\event\activity_management_viewed' => 'mod_bigbluebuttonbn\activity_management_viewed',
'\mod_bigbluebuttonbn\event\live_session_event' => 'mod_bigbluebuttonbn\live_session',
'\mod_bigbluebuttonbn\event\meeting_created' => 'mod_bigbluebuttonbn\meeting_created',
'\mod_bigbluebuttonbn\event\meeting_ended' => 'mod_bigbluebuttonbn\meeting_ended',
'\mod_bigbluebuttonbn\event\meeting_joined' => 'mod_bigbluebuttonbn\meeting_joined',
'\mod_bigbluebuttonbn\event\meeting_left' => 'mod_bigbluebuttonbn\meeting_left',
'\mod_bigbluebuttonbn\event\recording_deleted' => 'mod_bigbluebuttonbn\recording_deleted',
'\mod_bigbluebuttonbn\event\recording_edited' => 'mod_bigbluebuttonbn\recording_edited',
'\mod_bigbluebuttonbn\event\recording_imported' => 'mod_bigbluebuttonbn\recording_imported',
'\mod_bigbluebuttonbn\event\recording_protected' => 'mod_bigbluebuttonbn\recording_protected',
'\mod_bigbluebuttonbn\event\recording_published' => 'mod_bigbluebuttonbn\recording_published',
'\mod_bigbluebuttonbn\event\recording_unprotected' => 'mod_bigbluebuttonbn\recording_unprotected',
'\mod_bigbluebuttonbn\event\recording_unpublished' => 'mod_bigbluebuttonbn\recording_unpublished',
'\mod_bigbluebuttonbn\event\recording_viewed' => 'mod_bigbluebuttonbn\recording_viewed',

  

// Block comments.
### User created a comment in the block section (Has to be enabled by course-Admin)
'\block_comments\event\comment_created' => 'block_comments\comment_created',
On the right sight, users can open the block section of a course. Only Admins can add specific actions actions to blocks for example comments.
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
      "id": "http://127.0.0.1:8080",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/comment",
        "name": {
          "en": "comment in page_comments"
        },
        "description": {
          "en": "the comment to the activity"
        }
      }
    },
    "timestamp": "2023-08-11T13:23:39+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\block_comments\\event\\comment_created",
          "event_function": "\\src\\transformer\\events\\block_comments\\comment_created"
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
### User deleted a comment in the block section
'\block_comments\event\comment_deleted' => 'block_comments\comment_deleted',
Users can only delete their own comments. Admins can delete all comments. 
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
      "id": "http://127.0.0.1:8080",
      "definition": {
        "type": "http://activitystrea.ms/schema/1.0/comment",
        "name": {
          "en": "comment in comment id: 3"
        },
        "description": {
          "en": "deleted"
        }
      }
    },
    "timestamp": "2023-08-11T13:23:45+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\block_comments\\event\\comment_deleted",
          "event_function": "\\src\\transformer\\events\\block_comments\\comment_deleted"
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

  

// Book.
### User clicked on print a book
'\booktool_print\event\book_printed' => 'mod_book\book_printed',
Inside the book-activity, the user has to click "More" and can find the option "Print book".
The system throws the event as soon the Button is clicked. The user however can afterwards cancel the operation and the system will not know if the user has printed or closed the dialog.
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
      "id": "http://activitystrea.ms/schema/1.0/read",
      "display": {
        "en": "print"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/book/tool/print/index.php?id=12",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/book",
        "name": {
          "en": "book hello"
        },
        "description": {
          "en": "the book activity"
        }
      }
    },
    "timestamp": "2023-08-11T13:45:45+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\booktool_print\\event\\book_printed",
          "event_function": "\\src\\transformer\\events\\mod_book\\book_printed"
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
### User clicked on print a book-chapter
'\booktool_print\event\chapter_printed' => 'mod_book\chapter_printed',
Inside the book-activity, the user has to click "More" and can find the option "Print this chapter".
The system throws the event as soon the Button is clicked. The user however can afterwards cancel the operation and the system will not know if the user has printed or closed the dialog.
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
      "id": "http://activitystrea.ms/schema/1.0/read",
      "display": {
        "en": "printed"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/book/tool/print/index.php?id=12&chapterid=1",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/chapter",
        "name": {
          "en": "chapter Chapter One"
        },
        "description": {
          "en": "the chapter of the book"
        }
      }
    },
    "timestamp": "2023-08-11T13:39:22+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\booktool_print\\event\\chapter_printed",
          "event_function": "\\src\\transformer\\events\\mod_book\\chapter_printed"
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
            "id": "http://127.0.0.1:8080/mod/book/view.php?id=12",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/book",
              "name": {
                "en": "hello"
              },
              "description": {
                "en": "the module book of the course"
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
### User viewed a book-chapter (has to open Book-Activity first)
'\mod_book\event\chapter_viewed' => 'mod_book\chapter_viewed',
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
      "id": "http://127.0.0.1:8080/mod/book/view.php?id=12&chapterid=1",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/chapter",
        "name": {
          "en": "Chapter One"
        },
        "description": {
          "en": "Darkness"
        }
      }
    },
    "timestamp": "2023-08-11T13:33:11+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_book\\event\\chapter_viewed",
          "event_function": "\\src\\transformer\\events\\mod_book\\chapter_viewed"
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
            "id": "http://127.0.0.1:8080/mod/book/view.php?id=12",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/book",
              "name": {
                "en": "hello"
              },
              "description": {
                "en": "the module book of the course"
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
### User clicked on book-activity in a course
'\mod_book\event\course_module_instance_list_viewed' => 'all\event\course_module_instance_list_viewed',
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
      "id": "http://127.0.0.1:8080/mod/book/view.php?id=12",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/book",
        "name": {
          "en": "hello"
        },
        "description": {
          "en": "the module book of the course"
        }
      }
    },
    "timestamp": "2023-08-11T13:36:45+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_book\\event\\course_module_viewed",
          "event_function": "\\src\\transformer\\events\\mod_book\\course_module_viewed"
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
### User clicked on book-activity inside of a course
'\mod_book\event\course_module_viewed' => 'mod_book\course_module_viewed',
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
      "id": "http://127.0.0.1:8080/mod/book/view.php?id=12",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/book",
        "name": {
          "en": "hello"
        },
        "description": {
          "en": "the module book of the course"
        }
      }
    },
    "timestamp": "2023-08-11T13:49:25+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_book\\event\\course_module_viewed",
          "event_function": "\\src\\transformer\\events\\mod_book\\course_module_viewed"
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

  

// Chat.

'\mod_chat\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_chat\event\course_module_viewed' => 'mod_chat\course_module_viewed',

'\mod_chat\event\message_sent' => 'mod_chat\message_sent',

'\mod_chat\event\sessions_viewed' => 'mod_chat\sessions_viewed',

  

// Checklist.

'\mod_checklist\event\checklist_completed' => 'mod_checklist\checklist_completed',

'\mod_checklist\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_checklist\event\course_module_viewed' => 'mod_checklist\course_module_viewed',

'\mod_checklist\event\student_checks_updated' => 'mod_checklist\student_checks_updated',

  

// Choice.

'\mod_choice\event\answer_created' => 'mod_choice\answer_created',

'\mod_choice\event\answer_deleted' => 'mod_choice\answer_deleted',

'\mod_choice\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_choice\event\course_module_viewed' => 'mod_choice\course_module_viewed',

  

// Choice group.

'\mod_choicegroup\event\choice_removed' => 'mod_choicegroup\choice_removed',

'\mod_choicegroup\event\choice_updated' => 'mod_choicegroup\choice_updated',

'\mod_choicegroup\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

  

// Database.

'\mod_data\event\comment_created' => 'mod_data\comment_created',

'\mod_data\event\comment_deleted' => 'mod_data\comment_deleted',

'\mod_data\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_data\event\course_module_viewed' => 'mod_data\course_module_viewed',

'\mod_data\event\record_created' => 'mod_data\record_created',

'\mod_data\event\record_deleted' => 'mod_data\record_deleted',

'\mod_data\event\record_updated' => 'mod_data\record_updated',

  

// Facetoface.

'\mod_facetoface\event\cancel_booking' => 'mod_facetoface\cancel_booking',

'\mod_facetoface\event\course_module_viewed' => 'mod_facetoface\course_module_viewed',

'\mod_facetoface\event\signup_success' => 'mod_facetoface\signup_success',

'\mod_facetoface\event\take_attendance' => 'mod_facetoface\take_attendance',

  

// Feedback.
### User viewed instance-list of feedback activity in a course
'\mod_feedback\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',
I could not find the path how to find the list view, only the direct moodle url (with the help of moodle github code search)
Moodle-Url = http://localhost/mod/feedback/index.php?id=2 (courseId = 2)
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
      "id": "http://127.0.0.1:8080/mod/feedback/index.php?id=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/collection-simple",
        "name": {
          "en": "list of module instances"
        },
        "description": {
          "en": "list of instances for the course module feedback"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-11T12:35:59+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_feedback\\event\\course_module_instance_list_viewed",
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
### User clicked on a Feedback activity
'\mod_feedback\event\course_module_viewed' => 'mod_feedback\course_module_viewed',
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
      "id": "http://127.0.0.1:8080/mod/feedback/view.php?id=3",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/survey",
        "name": {
          "en": "ILS Fragebogen"
        },
        "description": {
          "en": "the module feedback of the course"
        }
      }
    },
    "timestamp": "2023-08-11T11:43:37+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_feedback\\event\\course_module_viewed",
          "event_function": "\\src\\transformer\\events\\mod_feedback\\course_module_viewed"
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
### User submitted/completed a Feedback
'\mod_feedback\event\response_submitted' => 'mod_feedback\response_submitted\handler',
User successfully completed a Feedback/ answered all needed questions and pressed continue.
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
      "id": "http://activitystrea.ms/schema/1.0/submit",
      "display": {
        "en": "submitted"
      }
    },
    "object": {
      "id": "http://127.0.0.1:8080/mod/feedback/show_entries.php=id3&userid=7&showcompleted=1",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/attempt",
        "name": {
          "en": "attempt"
        },
        "description": {
          "en": "the attempt of the quiz"
        }
      }
    },
    "timestamp": "2023-08-11T11:49:38+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_feedback\\event\\response_submitted",
          "event_function": "\\src\\transformer\\events\\mod_feedback\\response_submitted\\handler"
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
            "id": "http://127.0.0.1:8080/mod/feedback/view.php?id=3",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/survey",
              "name": {
                "en": "ILS Fragebogen"
              },
              "description": {
                "en": "the module feedback of the course"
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
### Admin/Teacher deletes a Feedback Response
'\mod_feedback\event\response_deleted' => 'mod_feedback\response_deleted',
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
      "id": "http://127.0.0.1:8080/mod/feedback/show_entries.php=id3&userid=2&showcompleted=1",
      "definition": {
        "type": "http://adlnet.gov/expapi/activities/attempt",
        "name": {
          "en": "attempt"
        },
        "description": {
          "en": "the attempt of the quiz"
        }
      }
    },
    "timestamp": "2023-08-11T11:54:09+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_feedback\\event\\response_deleted",
          "event_function": "\\src\\transformer\\events\\mod_feedback\\response_deleted"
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
            "id": "http://127.0.0.1:8080/mod/feedback/view.php?id=3",
            "definition": {
              "type": "http://id.tincanapi.com/activitytype/survey",
              "name": {
                "en": "ILS Fragebogen"
              },
              "description": {
                "en": "the module feedback of the course"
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
  

// Folder.

'\mod_folder\event\all_files_downloaded' => 'mod_folder\all_files_downloaded',
### User viewed instance-list of activity folder in a course
'\mod_folder\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',
I could not find the path how to find the list view, only the direct moodle url (with the help of moodle github code search) 
Moodle-Url = http://localhost/mod/folder/index.php?id=2 (courseId = 2)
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
      "id": "http://127.0.0.1:8080/mod/folder/index.php?id=2",
      "definition": {
        "type": "http://id.tincanapi.com/activitytype/collection-simple",
        "name": {
          "en": "list of module instances"
        },
        "description": {
          "en": "list of instances for the course module folder"
        },
        "extensions": {
          "https://w3id.org/learning-analytics/learning-management-system/external-id": ""
        }
      }
    },
    "timestamp": "2023-08-11T13:08:45+01:00",
    "context": {
      "platform": "Moodle",
      "language": "en",
      "extensions": {
        "http://lrs.learninglocker.net/define/extensions/info": {
          "http://moodle.org": "4.0.4 (Build: 20220912)",
          "https://github.com/xAPI-vle/moodle-logstore_xapi": "",
          "event_name": "\\mod_folder\\event\\course_module_instance_list_viewed",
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

'\mod_folder\event\course_module_viewed' => 'mod_folder\course_module_viewed',

  

// Forum.

'\mod_forum\event\assessable_uploaded' => 'mod_forum\assessable_uploaded',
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
'\mod_forum\event\course_module_viewed' => 'mod_forum\course_module_viewed',

'\mod_forum\event\course_searched' => 'mod_forum\course_searched',

'\mod_forum\event\discussion_created' => 'mod_forum\discussion_created',

'\mod_forum\event\discussion_deleted' => 'mod_forum\discussion_deleted',

'\mod_forum\event\discussion_viewed' => 'mod_forum\discussion_viewed',

'\mod_forum\event\discussion_subscription_created' => 'mod_forum\discussion_subscription_created',

'\mod_forum\event\discussion_subscription_deleted' => 'mod_forum\discussion_subscription_deleted',

'\mod_forum\event\post_created' => 'mod_forum\post_created',

'\mod_forum\event\post_deleted' => 'mod_forum\post_deleted',

'\mod_forum\event\post_updated' => 'mod_forum\post_updated',

'\mod_forum\event\readtracking_disabled' => 'mod_forum\readtracking_disabled',

'\mod_forum\event\readtracking_enabled' => 'mod_forum\readtracking_enabled',

'\mod_forum\event\subscription_created' => 'mod_forum\subscription_created',

'\mod_forum\event\subscription_deleted' => 'mod_forum\subscription_deleted',

'\mod_forum\event\user_report_viewed' => 'mod_forum\user_report_viewed',

  

// Glossary.

'\mod_glossary\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_glossary\event\course_module_viewed' => 'mod_glossary\course_module_viewed',

'\mod_glossary\event\comment_created' => 'mod_glossary\comment_created',

'\mod_glossary\event\comment_deleted' => 'mod_glossary\comment_deleted',

'\mod_glossary\event\entry_created' => 'mod_glossary\entry_created',

'\mod_glossary\event\entry_deleted' => 'mod_glossary\entry_deleted',

'\mod_glossary\event\entry_updated' => 'mod_glossary\entry_updated',

'\mod_glossary\event\entry_viewed' => 'mod_glossary\entry_viewed',

  

// Grade report.

'\gradereport_overview\event\grade_report_viewed' => 'gradereport_overview\grade_report_viewed',

'\gradereport_user\event\grade_report_viewed' => 'gradereport_user\grade_report_viewed',

  

// Group choice.

'\mod_choicegroup\event\course_module_viewed' => 'all\course_module_viewed',

  

// H5P activity.

'\mod_h5pactivity\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_h5pactivity\event\course_module_viewed' => 'mod_h5pactivity\course_module_viewed',

'\mod_h5pactivity\event\report_viewed' => 'mod_h5pactivity\report_viewed',

'\mod_h5pactivity\event\statement_received' => 'mod_h5pactivity\statement_received',

  

// Imscp.

'\mod_imscp\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_imscp\event\course_module_viewed' => 'all\course_module_viewed',

  

// Lesson.

'\mod_lesson\event\content_page_viewed' => 'mod_lesson\content_page_viewed',

'\mod_lesson\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_lesson\event\course_module_viewed' => 'mod_lesson\course_module_viewed',

'\mod_lesson\event\lesson_ended' => 'mod_lesson\lesson_ended',

'\mod_lesson\event\lesson_restarted' => 'mod_lesson\lesson_restarted',

'\mod_lesson\event\lesson_resumed' => 'mod_lesson\lesson_resumed',

'\mod_lesson\event\lesson_started' => 'mod_lesson\lesson_started',

'\mod_lesson\event\question_answered' => 'mod_lesson\question_answered',

'\mod_lesson\event\question_viewed' => 'mod_lesson\question_viewed',

  

// Lti.

'\mod_lti\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_lti\event\course_module_viewed' => 'mod_lti\course_module_viewed',

  

// Page.

'\mod_page\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_page\event\course_module_viewed' => 'mod_page\course_module_viewed',

  

// Quesionnaire.

'\mod_questionnaire\event\all_responses_viewed' => 'mod_questionnaire\all_responses_viewed',

'\mod_questionnaire\event\attempt_resumed' => 'mod_questionnaire\attempt_resumed',

'\mod_questionnaire\event\attempt_saved' => 'mod_questionnaire\attempt_saved',

'\mod_questionnaire\event\attempt_submitted' => 'mod_questionnaire\attempt_submitted',

'\mod_questionnaire\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_questionnaire\event\course_module_viewed' => 'mod_questionnaire\course_module_viewed',

'\mod_questionnaire\event\response_viewed' => 'mod_questionnaire\response_viewed',

  

// Quiz.

'\mod_quiz\event\attempt_abandoned' => 'mod_quiz\attempt_submitted\handler',

'\mod_quiz\event\attempt_started' => 'mod_quiz\attempt_started',

'\mod_quiz\event\attempt_reviewed' => 'mod_quiz\attempt_reviewed',

'\mod_quiz\event\attempt_submitted' => 'mod_quiz\attempt_submitted\handler',

'\mod_quiz\event\attempt_summary_viewed' => 'mod_quiz\attempt_summary_viewed',

'\mod_quiz\event\attempt_viewed' => 'mod_quiz\attempt_viewed',

'\mod_quiz\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_quiz\event\course_module_viewed' => 'mod_quiz\course_module_viewed',

  

// Resource.

'\mod_resource\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_resource\event\course_module_viewed' => 'mod_resource\course_module_viewed',

  

// Scheduler.

'\mod_scheduler\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_scheduler\event\booking_added' => 'mod_scheduler\booking_added',

'\mod_scheduler\event\booking_form_viewed' => 'mod_scheduler\booking_form_viewed',

'\mod_scheduler\event\booking_removed' => 'mod_scheduler\booking_removed',

  

// Scorm.

'\mod_scorm\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_scorm\event\course_module_viewed' => 'mod_scorm\course_module_viewed',

'\mod_scorm\event\sco_launched' => 'mod_scorm\sco_launched',

'\mod_scorm\event\scoreraw_submitted' => 'mod_scorm\scoreraw_submitted',

'\mod_scorm\event\status_submitted' => 'mod_scorm\status_submitted',

  

// Survey.

'\mod_survey\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_survey\event\course_module_viewed' => 'mod_survey\course_module_viewed',

'\mod_survey\event\response_submitted' => 'mod_survey\response_submitted',

  

// Tool user tours.

'\tool_usertours\event\tour_ended' => 'tool_usertours\tour_ended',

'\tool_usertours\event\tour_started' => 'tool_usertours\tour_started',

  

// Url.

'\mod_url\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_url\event\course_module_viewed' => 'mod_url\course_module_viewed',

  

// Wiki.

'\mod_wiki\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_wiki\event\course_module_viewed' => 'mod_wiki\course_module_viewed',

'\mod_wiki\event\comment_created' => 'mod_wiki\comment_created',

'\mod_wiki\event\comment_deleted' => 'mod_wiki\comment_deleted',

'\mod_wiki\event\comments_viewed' => 'mod_wiki\comments_viewed',

'\mod_wiki\event\page_created' => 'mod_wiki\page_created',

'\mod_wiki\event\page_deleted' => 'mod_wiki\page_deleted',

'\mod_wiki\event\page_diff_viewed' => 'mod_wiki\page_diff_viewed',

'\mod_wiki\event\page_history_viewed' => 'mod_wiki\page_history_viewed',

'\mod_wiki\event\page_map_viewed' => 'mod_wiki\page_map_viewed',

'\mod_wiki\event\page_updated' => 'mod_wiki\page_updated',

'\mod_wiki\event\page_version_deleted' => 'mod_wiki\page_version_deleted',

'\mod_wiki\event\page_version_restored' => 'mod_wiki\page_version_restored',

'\mod_wiki\event\page_version_viewed' => 'mod_wiki\page_version_viewed',

'\mod_wiki\event\page_viewed' => 'mod_wiki\page_viewed',

  

// Wooclap.

'\mod_wooclap\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_wooclap\event\course_module_viewed' => 'all\course_module_viewed',

  

// Workshop.

'\mod_workshop\event\assessable_uploaded' => 'mod_workshop\assessable_uploaded',

'\mod_workshop\event\course_module_instance_list_viewed' => 'all\course_module_instance_list_viewed',

'\mod_workshop\event\course_module_viewed' => 'mod_workshop\course_module_viewed',

'\mod_workshop\event\submission_assessed' => 'mod_workshop\submission_assessed',

'\mod_workshop\event\submission_created' => 'mod_workshop\submission_created',

'\mod_workshop\event\submission_deleted' => 'mod_workshop\submission_deleted',

'\mod_workshop\event\submission_reassessed' => 'mod_workshop\submission_reassessed',

'\mod_workshop\event\submission_updated' => 'mod_workshop\submission_updated',

'\mod_workshop\event\submission_viewed' => 'mod_workshop\submission_viewed',

  

// Totara.

'\totara_program\event\program_assigned' => 'totara_program\program_assigned'
