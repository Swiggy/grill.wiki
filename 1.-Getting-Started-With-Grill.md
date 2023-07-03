## Starting/Stopping a Grill
* To Start one Grill 
```
grl := grillHTTP.HTTP{}
err := grl.Start(context.Background())
err := grl.Stop(context.Background())
``` 
* To Start/Stop Multiple Grills 
```
grills := Grills{
    HTTP:   &grillHTTP.HTTP{},
    GRPC:   &grillGRPC.GRPC{},
    Dynamo: &grillDynamo.Dynamo{},
}
err := grill.StartAll(context.Background(), grills.HTTP, grills.GRPC, grills.Dynamo)
err := grill.StopAll(context.Background(), grills.HTTP, grills.GRPC, grills.Dynamo)
``` 

## Writing Tests
```
func getTests(httpGrill *grillhttp.HTTP) []grill.TestCase {
    testStub = grillhttp.Stub{
        Request: grillhttp.Request{Method:"GET",UrlPath:"/test"},
        Response: grillhttp.Response{Status: 200,Body: "PASS"},
    }

    return []grill.TestCase{
        {
            Name: "TestHTTPStub",
            Stubs: []grill.Stub{
                httpGrill.Stub(&testStub),
            },
            Action: func() interface{} {
                res, err := http.Get(fmt.Sprintf("http://localhost:%s/test", grl.Port()))
                if err != nil {
                    return err
                }
                if res == nil || res.Body == nil {
                    return nil
                }
                defer res.Body.Close()
                got, _ := ioutil.ReadAll(res.Body)
        
                return grill.ActionOutput(string(got), res.StatusCode, err)
            },
            Assertions: []grill.Assertion{
                grill.AssertOutput("PASS", http.StatusOK, nil),
                httpGrill.AssertCount(&testStub.Request, 1),
                
                // Check Items in Database, messages in kafka topics, dp events etc.
            },
            Cleaners: []grill.Cleaner{
                httpGrill.ResetAllStubs(),
            },
        },
    }
    }
}

```
## Running Tests
* To run a single test use `Run()` method on the testcase.
```
test := grill.TestCase{}
test.Run(t)
```
* To run multiple tests use `grill.Run(t, tests)`.
```
tests := []grill.TestCase{test, test, test}
grill.Run(t, tests) 
```
* To run tests in parallel use `grill.RunParallel(t, tests)`. Only use this if your tests don't share state. 
```
tests := []grill.TestCase{test, test, test}
grill.RunParallel(t, tests)
```

## Testing Async Flows
* Use `grill.Try(deadline, minSuccess, assertion)` method to test async flows, like kafka etc.
* It fails if an assertion is not successful *minSuccess* times in the given deadline.
* As a best practice keep minSuccess > 1 to make sure the assertion didn't succeed in an intermediate state.
```
grill.Try(time.Second, 3, grill.AssertOutput("PASS", http.StatusOK, nil))
```

## Testing Negative Assertions
* To test assertions which should fail, wrap them using `grill.Not(assertion)`.
```
grill.Not(grill.AssertOutput("PASS", http.StatusOK, nil))
```

## Writing Custom Stubs, Assertions and Cleaners
* Implement the corresponding interface
* Wrap any function using `grill.StubFunc(fn)`, `grill.AssertionFunc(fn)` or `grill.CleanerFunc(fn)`.
```
grill.StubFn(func() error {
    return fmt.Errorf("setting up resources")
}) 

grill.AssertFn(func() error {
    return fmt.Errorf("i will always fail")
}) 

grill.CleanerFn(func() error {
    return fmt.Println("cleaning up resources")
}) 
```


## Setting up Functional Tests in your Application
Follow the four step process for setting up functional tests in any application 
1) Start all required Grills
2) Setup Env 
3) Start Application and Wait for Health Check to pass
4) Run Functional Tests

```
func FunctionalTests(t *testing.T) {
    // setup grills
    httpGrill := grillhttp.HTTP{}
    if err := helper.Start(); err != nil {
        return err
    }

    // setup env 
    _ = os.Setenv("APP_PORT", httpGrill.Port())

    // start application 
    go server.Run(context.Background())
    waitForHealthCheck()
    
    // Run The tests
    grill.Run(t, getTests(httpGrill))
}

```