present different View Controllers dynamically based on certain conditions in code or you may want to show a View Controller directly, without using the storyboard Segue

```swift 
let mainStoryboard = UIStoryboard(name: "Main", bundle: nil)
let userVC = mainStoryboard.instantiateViewControllerWithIdentifier("userVC") as! UserViewController

presentViewController(userVC, animated: true, completion: nil)
```

dismiss a modal transition and return to the original view controller is to do it in code
```swift
dismissViewControllerAnimated(true, completion: nil)
```

pass data from a view controller to the view controller that is being presented

```swift 
override func prepareForSegue(segue: UIStoryboardSegue!, sender: AnyObject!) {
	var destinationViewController = segue.destinationViewController as PhotoViewController

	destinationViewController.image = self.imageView.image

}
```