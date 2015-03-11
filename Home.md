Welcome to the xslt wiki!

## Examples

These are not organized yet.
Just start with capturing them.

### namespace match

One way to get the namespace URI associated with a particular prefix
is using the `namespace::` axis.
This will give you a namespace node whose name is the prefix and
whose value is the namespace URI.
For example, you could get the default namespace URI on the document
element using the path:

```xslt
/*/namespace::*[name()='']
```

You might be able to use that to set up the namespace associations
for your XPathNavigator.
Be warned, though, that the `namespace::` axis is one of those
corners of XPath 1.0 that is not always implemented.

A second way of getting that namespace URI is to use the `namespace-uri()`
function on the document element. The expression:

```xslt
namespace-uri(/*)
```

will give you that namespace.

An alternative would be to forget about associating a prefix with
that namespace, and just make your path namespace-free. You can do
this by using the `local-name()` function whenever you need to refer
to an element whose namespace you do not know. For example:

```xslt
//*[local-name() = 'Element']
```

You could go one step further and test the namespace URI of the
element against the one of the document element, if you really
wanted:

```xslt
//*[local-name() = 'Element' and namespace-uri() = namespace-uri(/*)]
```

A final option, given that the namespace seems to mean nothing to
you, would be to run your XML through a filter that strips out the
namespaces. Then you will not have to worry about them in your XPath
at all. The easiest way to do that would be simply to remove the
xmlns attribute with a regular expression, but you could do something
more complex if you needed to do other tidying at the same time.

