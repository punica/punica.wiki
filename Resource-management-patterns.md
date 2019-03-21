# Resource management patterns

When a function allocates dynamic resources, locks a mutex or alters external context in any other way, single exit path design patterns should be used.

## Anti-pattern

The following function is an example of an ANTI-PATTERN.

```C
// This functions creates and sets foo if test pass
int foobarate(foobar_t *foobar, const char *test) {
    void *f, *oo, *foo; // long lived objects
    char *result;  // dynamic size temporary (function scope) variable
    
    f = malloc(1);
    if (f == NULL)
    {
        return -1;
    }
    memcpy(f, "f", 1);

    oo = malloc(2);
    if (oo == NULL)
    {
        free(f);
        return -1;
    }
    memcpy(oo, "oo", 2);
    
    foo = foo_new(f, oo);
    if (foo == NULL)
    {
        free(oo);
        free(f);
        return -1;
    }
    
    result = malloc(strlen(test));
    if (result == NULL)
    {
        free(foo);
        free(oo);
        free(f);
        return -1;
    }
    
    foobar_self_test(foobar, foo, result);
    
    if (strcmp(test, result) != 0)
    {
        free(result);
        free(foo);
        free(oo);
        free(f);
        return -1;
    }
    
    foobar_set_foo(foobar, foo);
    
    free(result);
    
    return 0;
}
```

Reasons to avoid this design:
* Forces programmer to keep track of every allocated resources in every part of the function
* Clutters function logic with cleanup code
* Adding or removing a resource require changes in multiple places (function exit points)
* Becomes very complicated if processing logic is non-linear (conditional resource allocation)

## Exit path

One possible way to implement example function in single exit path:

```C
// This functions creates and sets foo if test pass
int foobarate(foobar_t *foobar, const char *test) {
    void *f = NULL, *oo = NULL, *foo = NULL; // long lived objects
    char *result = NULL;  // dynamic size temporary (function scope) variable
    int ret = -1;
    
    f = malloc(1);
    if (f == NULL)
    {
        goto exit;
    }
    memcpy(f, "f", 1);

    oo = malloc(2);
    if (oo == NULL)
    {
        goto exit;
    }
    memcpy(oo, "oo", 2);
    
    foo = foo_new(f, oo);
    if (foo == NULL)
    {
        goto exit;
    }
    
    result = malloc(strlen(test));
    if (result == NULL)
    {
        goto exit;
    }
    
    foobar_self_test(foobar, foo, result);
    
    if (strcmp(test, result) != 0)
    {
        goto exit;
    }
    
    foobar_set_foo(foobar, foo);
    
    ret = 0;
    
exit:
    if (result != NULL)
    {
        free(result);
    }
    
    if (ret != 0)
    {
        if (foo != NULL)
        {
            free(foo);
        }
        if (oo != NULL)
        {
            free(oo);
        }
        if (f != NULL)
        {
            free(f);
        }
    }
    
    return ret;
}
```

This design of splitting the function into logic and cleanup section avoids all of the mentioned problems. However it should be noted, that introduction of additional sections/labels or any "business" logic into/past the cleanup section will inevitably lead to spaghetti code.
Use of repeating patterns of `if (x == NULL) goto exit;` and `if (x != NULL) free(x);` may be seen as a downside and if that's the case, simple definitions like `VERIFY_OR_EXIT(x != NULL)` could be adopted.

## Separate functions

```C
static void *duplicate_buffer_in_a_weird_way(void *original_buffer, const size_t buffer_size) {
    void *new_buffer = malloc(buffer_size);

    if (new_buffer == NULL)
    {
        return NULL;
    }

    memcpy(new_buffer, original_buffer, buffer_size);

    return new_buffer;
}

static int allocate_and_fill_f_and_oo(void **f, void **oo)
{
    f = duplicate_buffer_in_a_weird_way("f", 1);
    if (f == NULL)
    {
        return -1;
    }

    oo = duplicate_buffer_in_a_weird_way("oo", 2);
    if (oo == NULL)
    {
        free(f);
        return -1;
    }

    return 0;
}

static void clean_up_f_and_oo(void *f, void *oo)
{
    free(f);
    free(oo);
}

static void clean_up_foo_and_dependant_buffers(void *foo, void *f, void *oo)
{
    free(foo);
    clean_up_f_and_oo(f, oo);
}

/* NOTE: following function use is hypothetical!
    I left code as simmilar to original as possible....*/
static int compare_test_and_result(const char *test, char *result)
{
    if (strcmp(test, result) != 0)
    {
        return -1
    }

    return 0;
}

static int foobar_test_and_compare(foobar, foo, test)
{
    int status;
    char *result = malloc(strlen(test));
    if (result == NULL)
    {
        return -1;
    }

    foobar_self_test(foobar, foo, result);

    status = compare_test_and_result(test, result);

    free(result);
    return status;
}

// This functions creates and sets foo if test pass
int foobarate(foobar_t *foobar, const char *test)
{
    void *f = NULL, *oo = NULL, *foo = NULL; // long lived objects

    if (allocate_and_fill_f_and_oo(&f, &oo) != 0)
    {
        return -1;
    }

    foo = foo_new(f, oo);
    if (foo == NULL)
    {
        clean_up_f_and_oo(f, oo);
        return -1;
    }

    if (foobar_test_and_compare() != 0)
    {
        clean_up_foo_and_dependant_buffers(foo, f, oo);
        return -1;
    }

    foobar_set_foo(foobar, foo);
    return 0;
}
```

Although this seems like a longer solution, there are many empty lines to increase code readability. Some locally allocated resources are used in separate static functions to avoid unnecessary _cluttery-code_. Also clean up functions are implemented to make code even more readable.

This example might be used to avoid duplicate code and long functions which may appear when using _single exit path with `goto`_.