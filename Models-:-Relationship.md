## One to Many Relationship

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

# To get the gadgets of a student
student = Student.objects.get(id=1)
student_gadgets = student.gadget_set.all()
student_iphones = student.gadget_set.filter(type='phone')
```