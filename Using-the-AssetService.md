#Using the AssetService
##Getting an instance

To get an instance of the AssetService use the service locator interface

    $as = $this->getServiceLocator()->get('Bricks\AssetService');

## Using the AssetService

### Remove published assets

Remove all published assets

     $as->remove();

Remove assets given by modules

    $modules = array('YourModule','AnotherModule');
    $as->remove($modules);

### Publish Assets

On publishing less, scss or sass will be compiled to css files if the support is enabled.

    $modules = array('YourModule');
    $as->publish($modules);

### Optimizing Assets

The optimization creates minified files

    $modules = array('YourModule');
    $as->optimize($modules);