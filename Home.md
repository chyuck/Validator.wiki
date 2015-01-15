## Validator Wiki
 Validator is a model validation framework for .NET.


### Build Status
Main branch: [![Build status](https://ci.appveyor.com/api/projects/status/yt8bm01vohj8jbp4?svg=true)](https://ci.appveyor.com/project/chyuck/validator)


### Quick Start
[QuickStartTests.cs](https://github.com/chyuck/Validator/blob/master/Validator.Tests/QuickStartTests.cs)

####Validation attributes usage examples
    
    public class MyClass
    {
        [IntValidate("Id must be greater than 0.", MinValue = 1)]
        public int Id { get; set; }

        [StringValidate("Text must have lenghth between 2 and 100 characters.", MinLength = 2, MaxLength = 100)]
        public string Text { get; set; }

        [ComplexTypeValidate] // This attribute tells Validator to validate MyValueClass object
        [NotNullValidate("MyValue must be specified.")]
        public MyValueClass MyValue { get; set; }
    }

    public class MyValueClass
    {
        [NotNullValidate("Value must be specified.")]
        public object Value { get; set; }
    }

####Validation example

    var myClass =
        new MyClass
        {
            Id = -1, // Invalid
            Text = "Some text", // Valid
            MyValue = // Valid
                new MyValueClass
                {
                    Value = null // Invalid
                }
        };

    var validator = new Validator();
    var validationErrors = validator.Validate(myClass);

    Assert.AreSame(myClass, validationErrors.Object);
    Assert.AreEqual(2, validationErrors.Errors.Length);

    Assert.AreEqual("Id", validationErrors.Errors[0].Key);
    Assert.AreEqual("Id must be greater than 0.", validationErrors.Errors[0].Message);

    Assert.AreEqual("Value", validationErrors.Errors[1].Key);
    Assert.AreEqual("Value must be specified.", validationErrors.Errors[1].Message);