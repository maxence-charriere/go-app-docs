<!-- wiki:ignore -->

## Intro

Use an [app.Handler](/reference#Handler) with an in-memory HTTP request to test server-side prerendering. Use [app.NewTestEngine](/reference#NewTestEngine) to test component initialization and asynchronous updates.

Put the examples in a `_test.go` file. Use `testing` and `github.com/maxence-charriere/go-app/v11/pkg/app` in the import block. For the prerendering example, add `net/http`, `net/http/httptest`, and `strings`.

## Component server prerendering

[Prerendering](/components#prerender) calls `OnPreRender` on the server before rendering the component to HTML. Pass an in-memory request to an [app.Handler](/reference#Handler) and check the response.

```go
type prerenderedTitle struct {
	app.Compo

	title string
}

func (c *prerenderedTitle) OnPreRender(ctx app.Context) {
	c.title = "Testing Prerendering"
}

func (c *prerenderedTitle) Render() app.UI {
	return app.H1().Text(c.title)
}

func TestComponentPreRendering(t *testing.T) {
	const path = "/testing/prerender"
	app.Route(path, func() app.Composer { return &prerenderedTitle{} })

	request := httptest.NewRequest(http.MethodGet, path, nil)
	response := httptest.NewRecorder()
	handler := &app.Handler{}
	handler.ServeHTTP(response, request)

	if response.Code != http.StatusOK {
		t.Fatalf("unexpected HTTP status: %d", response.Code)
	}
	if !strings.Contains(response.Body.String(), "<h1>Testing Prerendering</h1>") {
		t.Fatal("response is missing the prerendered title")
	}
}
```

## Component client lifecycle

Use a [test engine](/reference#TestEngine) in a native Go test to exercise shared lifecycle hooks such as `OnInit`. To exercise a browser-only hook such as `OnMount`, run a browser-based WebAssembly test.

```go
type initializedTitle struct {
	app.Compo

	title string
}

func (c *initializedTitle) OnInit() {
	c.title = "Testing Initialization"
}

func (c *initializedTitle) Render() app.UI {
	return app.H1().Text(c.title)
}

func TestComponentLifecycle(t *testing.T) {
	compo := &initializedTitle{}
	engine := app.NewTestEngine()
	if err := engine.Load(compo); err != nil {
		t.Fatal(err)
	}
	engine.ConsumeAll()

	if compo.title != "Testing Initialization" {
		t.Fatal("bad component title:", compo.title)
	}
}
```

## Asynchronous operations

Start background work with `ctx.Async` and use `ctx.Dispatch` to apply the result on the engine's queue. Call `ConsumeAll` to wait for the background work and process the queued update. This native test starts the work from `OnPreRender` and observes the resulting state change.

```go
type asyncTitle struct {
	app.Compo

	title string
}

func (c *asyncTitle) Render() app.UI {
	return app.H1().Text(c.title)
}

func (c *asyncTitle) OnPreRender(ctx app.Context) {
	ctx.ObserveState("test-title", &c.title)
	ctx.Async(func() {
		title := "Testing Async"
		ctx.Dispatch(func(ctx app.Context) {
			ctx.SetState("test-title", title)
		})
	})
}

func TestComponentAsync(t *testing.T) {
	compo := &asyncTitle{}
	engine := app.NewTestEngine()
	if err := engine.Load(compo); err != nil {
		t.Fatal(err)
	}
	engine.ConsumeAll()

	if compo.title != "Testing Async" {
		t.Fatal("bad component title:", compo.title)
	}
}
```

## UI elements

Use [app.Match](/reference#Match) to compare an expected element with a node in a UI tree. Optional indices select the child to compare at each level.

```go
func TestUIElement(t *testing.T) {
	tree := app.Div().Body(
		app.H1().Class("title").Text("Hello"),
	)

	if err := app.Match(app.H1().Class("title"), tree, 0); err != nil {
		t.Fatal(err)
	}
	if err := app.Match(app.Text("Hello"), tree, 0, 0); err != nil {
		t.Fatal(err)
	}
}
```

## Next

- [Actions](/actions)
- [Reference](/reference)
