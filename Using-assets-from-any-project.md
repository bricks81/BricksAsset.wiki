Using assets from a package that not support zf2 module manager you can use the configuration to point to the directory where the files a located. Have a look for the module name. No back-/slash allowed here. The module name mustn't conflict with an existing module name.

    // ... Inside your Application module config
	'Bricks' => array(
		'BricksAsset' => array(
			'moduleSpecific' => array(
				'Application' => array(
					'moduleAssetsPath' => dirname(__DIR__).'/public',
				),
				'jquery' => array(
					'moduleAssetsPath' => './vendor/components/jquery',	
				),
				'jqueryui' => array(
					'moduleAssetsPath' => './vendor/components/jqueryui',
				),
				'modernizr' => array(
					'moduleAssetsPath' => './vendor/components/modernizr',
				),
				'bootstrap' => array(
					'moduleAssetsPath' => './vendor/components/bootstrap',
				),
				'font-awesome' => array(
					'moduleAssetsPath' => './vendor/components/font-awesome',
				),
			),
		),
	),