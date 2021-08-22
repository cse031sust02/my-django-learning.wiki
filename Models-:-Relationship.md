## Many to One Relationship

```python
models.py

class Student(models.Model):
    name = models.CharField(max_length=255)
    reg_no = models.CharField(max_length=255)

    def __str__(self):
        return self.name


class Gadget(models.Model):
    title = models.CharField(max_length=255)
    type = models.CharField(max_length=255)
    student = models.ForeignKey(Student, on_delete=models.CASCADE)
```

```python
views.py

## STUDENT SIDE
student = Student.objects.get(id=1)

# To get the gadgets of the student
student_gadgets = student.gadget_set.all()
student_phones = student.gadget_set.filter(type='phone')

# To create a new gadgets of the student
student.gadget_set.create(title='Iphone 7', type='phone')

## GADGET SIDE
gadget = Gadget.objects.get(id=1)
gadget_student_name = gadget.student.name

# get only Talha's gadgets
gadgets.filter(student__name="Talha")

## MIX
john = Student.objects.get(id=2)
mackbook = Gadget.objects.get(id=2)
john.gadget_set.add(mackbook)

```

## Good Read
- https://stackoverflow.com/a/19924648