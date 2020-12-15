The frontend uses [sass](https://sass-lang.com/documentation) for its styling, not plain css.  This allows developers to use standardized css colors without having to know or copy the exact hex value; instead, they can reference a variable from another file directly.

The global styles and sass variables can be found under [src/_vars.scss](https://github.com/Cyber4All/clark-client/blob/master/src/_vars.scss).  Standardized colors, font sizes, svg patterns, and other sass functions such as mix-ins are found here.  Make sure to use these standardized styles whenever possible to make it easy to switch out colors in the event the platform undergoes a redesign.  In pull requests (PRs), reviewers will ask you to use the standardized sass variables if you don't use them in a component you create or update.

To import it in your components style sheet, reference it like the following:

```
@import '~_vars.scss';

.some_class {
   background-color: $light-blue;
}
```