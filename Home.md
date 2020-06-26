1. Main URL 변경


`@GetMapping("/api/v1")
	public String home(Model model) {
 ...
`

![1](https://user-images.githubusercontent.com/16772440/85835642-6263a700-b7d0-11ea-9ccb-a5babaa6c734.PNG)



2. API method

   1) Create/Add(POST)

   ![2-1](https://user-images.githubusercontent.com/16772440/85835647-6394d400-b7d0-11ea-8794-7116bb91988f.PNG)

   ![2-1-2](https://user-images.githubusercontent.com/16772440/85835649-642d6a80-b7d0-11ea-8085-a1c5a3cc7344.PNG)

   2) Get

   ![3-1](https://user-images.githubusercontent.com/16772440/85835650-642d6a80-b7d0-11ea-8235-ef7035874d90.PNG)

   ![3-2](https://user-images.githubusercontent.com/16772440/85835654-64c60100-b7d0-11ea-80ae-810f12149cb2.PNG)

   ![3-3](https://user-images.githubusercontent.com/16772440/85835656-655e9780-b7d0-11ea-8aca-3d48e367e28f.PNG)

   3) UPDATE

   ![3-4](https://user-images.githubusercontent.com/16772440/85835660-65f72e00-b7d0-11ea-9791-da3c8e20626d.PNG)

   ![3-4-1](https://user-images.githubusercontent.com/16772440/85835662-65f72e00-b7d0-11ea-93f2-f0c0371e48f3.PNG)

   4) DELETE

   ![4](https://user-images.githubusercontent.com/16772440/85835665-668fc480-b7d0-11ea-9cf6-e2d2ae9460ff.PNG)

   ![4-1](https://user-images.githubusercontent.com/16772440/85835667-67285b00-b7d0-11ea-90c2-d17ff98ae331.PNG)

   

   

3. Actuator

   ![5](https://user-images.githubusercontent.com/16772440/85835669-67285b00-b7d0-11ea-9d38-07a36b6215ba.PNG)

<details>
    <summary>Json 전문</summary>
    {
    "contexts": {
        "application": {
            "mappings": {
                "dispatcherServlets": {
                    "dispatcherServlet": [
                        {
                            "handler": "Actuator web endpoint 'beans'",
                            "predicate": "{GET /actuator/beans, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/beans"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'caches-cache'",
                            "predicate": "{GET /actuator/caches/{cache}, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/caches/{cache}"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'caches'",
                            "predicate": "{GET /actuator/caches, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/caches"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'caches-cache'",
                            "predicate": "{DELETE /actuator/caches/{cache}, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "DELETE"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/caches/{cache}"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'caches'",
                            "predicate": "{DELETE /actuator/caches}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "DELETE"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/caches"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'health'",
                            "predicate": "{GET /actuator/health, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/health"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'health-path'",
                            "predicate": "{GET /actuator/health/**, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/health/**"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'info'",
                            "predicate": "{GET /actuator/info, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/info"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'conditions'",
                            "predicate": "{GET /actuator/conditions, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/conditions"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'configprops'",
                            "predicate": "{GET /actuator/configprops, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/configprops"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'env'",
                            "predicate": "{GET /actuator/env, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/env"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'env-toMatch'",
                            "predicate": "{GET /actuator/env/{toMatch}, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/env/{toMatch}"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'logfile'",
                            "predicate": "{GET /actuator/logfile, produces [text/plain;charset=UTF-8]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/logfile"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "text/plain;charset=UTF-8",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'loggers'",
                            "predicate": "{GET /actuator/loggers, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/loggers"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'loggers-name'",
                            "predicate": "{POST /actuator/loggers/{name}, consumes [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ],
                                    "headers": [],
                                    "methods": [
                                        "POST"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/loggers/{name}"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'loggers-name'",
                            "predicate": "{GET /actuator/loggers/{name}, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/loggers/{name}"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'heapdump'",
                            "predicate": "{GET /actuator/heapdump, produces [application/octet-stream]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/heapdump"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/octet-stream",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'threaddump'",
                            "predicate": "{GET /actuator/threaddump, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/threaddump"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'threaddump'",
                            "predicate": "{GET /actuator/threaddump, produces [text/plain;charset=UTF-8]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/threaddump"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "text/plain;charset=UTF-8",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'metrics'",
                            "predicate": "{GET /actuator/metrics, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/metrics"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'metrics-requiredMetricName'",
                            "predicate": "{GET /actuator/metrics/{requiredMetricName}, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/metrics/{requiredMetricName}"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'scheduledtasks'",
                            "predicate": "{GET /actuator/scheduledtasks, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/scheduledtasks"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator web endpoint 'mappings'",
                            "predicate": "{GET /actuator/mappings, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping.OperationHandler",
                                    "name": "handle",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljava/util/Map;)Ljava/lang/Object;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator/mappings"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "Actuator root web endpoint",
                            "predicate": "{GET /actuator, produces [application/vnd.spring-boot.actuator.v3+json || application/vnd.spring-boot.actuator.v2+json || application/json]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.actuate.endpoint.web.servlet.WebMvcEndpointHandlerMapping.WebMvcLinksHandler",
                                    "name": "links",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljavax/servlet/http/HttpServletResponse;)Ljava/util/Map;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/actuator"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v3+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/vnd.spring-boot.actuator.v2+json",
                                            "negated": false
                                        },
                                        {
                                            "mediaType": "application/json",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.CustomerController#getCustomerById(long)",
                            "predicate": "{GET /api/customers/{id}}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.CustomerController",
                                    "name": "getCustomerById",
                                    "descriptor": "(J)Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/customers/{id}"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.CustomerController#getAllCustomers()",
                            "predicate": "{GET /api/customers}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.CustomerController",
                                    "name": "getAllCustomers",
                                    "descriptor": "()Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/customers"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.CustomerController#postCustomer(Customer)",
                            "predicate": "{POST /api/customers}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.CustomerController",
                                    "name": "postCustomer",
                                    "descriptor": "(Lkr/ac/hansung/cse/model/Customer;)Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "POST"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/customers"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.CustomerController#updateCustomer(long, Customer)",
                            "predicate": "{PUT /api/customers/{id}}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.CustomerController",
                                    "name": "updateCustomer",
                                    "descriptor": "(JLkr/ac/hansung/cse/model/Customer;)Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "PUT"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/customers/{id}"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.CustomerController#deleteCustomer(long)",
                            "predicate": "{DELETE /api/customers/{id}}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.CustomerController",
                                    "name": "deleteCustomer",
                                    "descriptor": "(J)Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "DELETE"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/customers/{id}"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.CustomerController#findByAge(int)",
                            "predicate": "{GET /api/customers/age/{age}}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.CustomerController",
                                    "name": "findByAge",
                                    "descriptor": "(I)Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/customers/age/{age}"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.CustomerController#deleteAllCustomers()",
                            "predicate": "{DELETE /api/customers}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.CustomerController",
                                    "name": "deleteAllCustomers",
                                    "descriptor": "()Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "DELETE"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/customers"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.HomeController#home(Model)",
                            "predicate": "{GET /api/v1}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.HomeController",
                                    "name": "home",
                                    "descriptor": "(Lorg/springframework/ui/Model;)Ljava/lang/String;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/v1"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.LoginController#showMyLoginPage()",
                            "predicate": "{GET /showMyLoginPage}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.LoginController",
                                    "name": "showMyLoginPage",
                                    "descriptor": "()Ljava/lang/String;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/showMyLoginPage"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.LoginController#showAccessDenied()",
                            "predicate": "{GET /access-denied}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.LoginController",
                                    "name": "showAccessDenied",
                                    "descriptor": "()Ljava/lang/String;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/access-denied"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.ProductController#findByAge(String)",
                            "predicate": "{GET /api/v1/Products/category/{category}}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.ProductController",
                                    "name": "findByAge",
                                    "descriptor": "(Ljava/lang/String;)Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/v1/Products/category/{category}"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.ProductController#postProduct(Product)",
                            "predicate": "{POST /api/v1/Products}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.ProductController",
                                    "name": "postProduct",
                                    "descriptor": "(Lkr/ac/hansung/cse/model/Product;)Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "POST"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/v1/Products"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.ProductController#getAllProducts()",
                            "predicate": "{GET /api/v1/Products}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.ProductController",
                                    "name": "getAllProducts",
                                    "descriptor": "()Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/v1/Products"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.ProductController#getProductById(int)",
                            "predicate": "{GET /api/v1/Products/{id}}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.ProductController",
                                    "name": "getProductById",
                                    "descriptor": "(I)Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "GET"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/v1/Products/{id}"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.ProductController#updateProduct(int, Product)",
                            "predicate": "{PUT /api/v1/Products/{id}}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.ProductController",
                                    "name": "updateProduct",
                                    "descriptor": "(ILkr/ac/hansung/cse/model/Product;)Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "PUT"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/v1/Products/{id}"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.ProductController#deleteProduct(int)",
                            "predicate": "{DELETE /api/v1/Products/{id}}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.ProductController",
                                    "name": "deleteProduct",
                                    "descriptor": "(I)Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "DELETE"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/v1/Products/{id}"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "kr.ac.hansung.cse.controller.ProductController#deleteAllProducts()",
                            "predicate": "{DELETE /api/v1/Products}",
                            "details": {
                                "handlerMethod": {
                                    "className": "kr.ac.hansung.cse.controller.ProductController",
                                    "name": "deleteAllProducts",
                                    "descriptor": "()Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [
                                        "DELETE"
                                    ],
                                    "params": [],
                                    "patterns": [
                                        "/api/v1/Products"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "org.springframework.boot.autoconfigure.web.servlet.error.BasicErrorController#error(HttpServletRequest)",
                            "predicate": "{ /error}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.autoconfigure.web.servlet.error.BasicErrorController",
                                    "name": "error",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;)Lorg/springframework/http/ResponseEntity;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [],
                                    "params": [],
                                    "patterns": [
                                        "/error"
                                    ],
                                    "produces": []
                                }
                            }
                        },
                        {
                            "handler": "org.springframework.boot.autoconfigure.web.servlet.error.BasicErrorController#errorHtml(HttpServletRequest, HttpServletResponse)",
                            "predicate": "{ /error, produces [text/html]}",
                            "details": {
                                "handlerMethod": {
                                    "className": "org.springframework.boot.autoconfigure.web.servlet.error.BasicErrorController",
                                    "name": "errorHtml",
                                    "descriptor": "(Ljavax/servlet/http/HttpServletRequest;Ljavax/servlet/http/HttpServletResponse;)Lorg/springframework/web/servlet/ModelAndView;"
                                },
                                "requestMappingConditions": {
                                    "consumes": [],
                                    "headers": [],
                                    "methods": [],
                                    "params": [],
                                    "patterns": [
                                        "/error"
                                    ],
                                    "produces": [
                                        {
                                            "mediaType": "text/html",
                                            "negated": false
                                        }
                                    ]
                                }
                            }
                        },
                        {
                            "handler": "ResourceHttpRequestHandler [\"classpath:/META-INF/resources/webjars/\"]",
                            "predicate": "/webjars/**",
                            "details": null
                        },
                        {
                            "handler": "ResourceHttpRequestHandler [\"classpath:/META-INF/resources/\", \"classpath:/resources/\", \"classpath:/static/\", \"classpath:/public/\", \"/\"]",
                            "predicate": "/**",
                            "details": null
                        }
                    ]
                },
                "servletFilters": [
                    {
                        "servletNameMappings": [],
                        "urlPatternMappings": [
                            "/*"
                        ],
                        "name": "webMvcMetricsFilter",
                        "className": "org.springframework.boot.actuate.metrics.web.servlet.WebMvcMetricsFilter"
                    },
                    {
                        "servletNameMappings": [],
                        "urlPatternMappings": [
                            "/*"
                        ],
                        "name": "requestContextFilter",
                        "className": "org.springframework.boot.web.servlet.filter.OrderedRequestContextFilter"
                    },
                    {
                        "servletNameMappings": [],
                        "urlPatternMappings": [
                            "/*"
                        ],
                        "name": "Tomcat WebSocket (JSR356) Filter",
                        "className": "org.apache.tomcat.websocket.server.WsFilter"
                    },
                    {
                        "servletNameMappings": [],
                        "urlPatternMappings": [
                            "/*"
                        ],
                        "name": "characterEncodingFilter",
                        "className": "org.springframework.boot.web.servlet.filter.OrderedCharacterEncodingFilter"
                    },
                    {
                        "servletNameMappings": [],
                        "urlPatternMappings": [
                            "/*"
                        ],
                        "name": "formContentFilter",
                        "className": "org.springframework.boot.web.servlet.filter.OrderedFormContentFilter"
                    }
                ],
                "servlets": [
                    {
                        "mappings": [],
                        "name": "default",
                        "className": "org.apache.catalina.servlets.DefaultServlet"
                    },
                    {
                        "mappings": [
                            "/"
                        ],
                        "name": "dispatcherServlet",
                        "className": "org.springframework.web.servlet.DispatcherServlet"
                    }
                ]
            },
            "parentId": null
        }
    }
}
</details>

