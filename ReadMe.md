# 📊 JaCoCo Test Coverage

<div align="center">
  <h3>☂️ Code Coverage for Java</h3>
  <h6>/build/reports/jacoco/test/html/index.html</h6>
  <img src="./images/image-1.png" alt="JaCoCo Coverage Report" width="600">
</div>

<br>

## **📈 JaCoCo Nedir?**
- **Ne yapar**: Java kodunuzun ne kadarının testlerle kaplandığını ölçer
- **Örnek**: Kodunuzun %80'i test edilmiş, %20'si test edilmemiş
```
🧪 Test çalışır → 📊 JaCoCo analiz eder → "Bu satır çalıştı mı?" → ✅ Coverage raporu
```

## **🎯 Coverage Türleri**
### **1. Line Coverage (Satır Kapsamı) 📝**
```
public int calculate(int a, int b) {
    if (a > 0) {        // ✅ Test edildi
        return a + b;   // ✅ Test edildi  
    }
    return 0;           // ❌ Test edilmedi
}
// Line Coverage: 66% (2/3 satır)
```

### **2. Branch Coverage (Dal Kapsamı) 🌳**
```
if (user.isActive()) {  // İki dal var: true/false
    // Dal 1: ✅ Test edildi
} else {
    // Dal 2: ❌ Test edilmedi  
}
// Branch Coverage: 50% (1/2 dal)
```

### **3. Method Coverage (Metot Kapsamı) 🔧**
```
✅ getUserById() → Test var
✅ saveUser() → Test var  
❌ deleteUser() → Test yok
// Method Coverage: 66% (2/3 metot)
```

## **⚙️ Gradle Konfigürasyonu**
```gradle
plugins {
    id 'jacoco'
}

jacoco {
    toolVersion = "0.8.13"
}

test {
    useJUnitPlatform()
    finalizedBy jacocoTestReport
}

jacocoTestReport {
    dependsOn test
    afterEvaluate {
        classDirectories.setFrom(files(classDirectories.files.collect {
            fileTree(dir: it, exclude: [
                '**/*Application.class',  // Ana sınıfları hariç tut
                '**/*Config.class',       // Config sınıfları
                '**/dto/**',              // DTO'lar
                '**/entity/**'            // Entity'ler
            ])
        }))
    }
}

jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                counter = 'LINE'
                value = 'COVEREDRATIO'
                minimum = 0.80  // Minimum %80 coverage
            }
        }
    }
}
```

## **📋 Coverage Raporu Okuma**
```
🟢 Yeşil: Test edilmiş kod satırları
🔴 Kırmızı: Test edilmemiş kod satırları  
🟡 Sarı: Kısmen test edilmiş dallar
```

### **📊 Rapor Örnegi:**
```
UserService.java
├── Line Coverage: 85% (17/20)
├── Branch Coverage: 75% (6/8)  
├── Method Coverage: 100% (4/4)
└── Class Coverage: 100% (1/1)

Missing Coverage:
❌ Line 25: Exception handling
❌ Line 30: Validation branch  
```

## **🎯 Best Practices**

### **✅ Ne Test Edilmeli:**
```
✅ Business logic (İş mantığı)
✅ Service katmanı  
✅ Util sınıfları
✅ Complex if/else yapıları
```

### **❌ Ne Test Edilmemeli:**
```
❌ Application.java (Ana sınıf)
❌ Configuration sınıfları
❌ DTO/Entity getter/setter'lar
❌ Simple delegation methods
```

### **🎯 Coverage Hedefleri:**
```
🥇 Excellent: %90+ coverage
🥈 Good: %80-90% coverage  
🥉 Acceptable: %70-80% coverage
❌ Poor: %70 altı coverage
```

## **⚡ Gradle Commands**
```bash
# Test çalıştır ve rapor oluştur
./gradlew test jacocoTestReport

# Coverage doğrulama (minimum %80)
./gradlew jacocoTestCoverageVerification

# HTML raporu görüntüle
open build/reports/jacoco/test/html/index.html
```

## **🚨 Sık Yapılan Hatalar**

### **1. 🔴 %100 Coverage Obsesyonu**
```
❌ Her şeyi test etmeye çalışmak
✅ Business logic'e odaklanmak
```

### **2. 🔴 Kalitesiz Test Yazma**
```java
❌ // Sadece coverage için
@Test 
void test() {
    service.method(); // Assert yok!
}

✅ // Gerçek test
@Test
void shouldReturnUserWhenValidId() {
    User result = service.getUser(1L);
    assertThat(result.getId()).isEqualTo(1L);
}
```

### **3. 🔴 Ana Sınıfları Test Etme**
```
❌ SpringBootApplication sınıfını test etmek
✅ JaCoCo exclude kullanmak
```

## **📁 Rapor Lokasyonları**
```
build/
├── reports/jacoco/test/
│   ├── html/index.html      # 🌐 Web raporu
│   ├── jacocoTestReport.xml # 📄 XML raporu  
│   └── jacocoTestReport.csv # 📊 CSV raporu
└── jacoco/test.exec         # 🔧 Raw data
```

<br>

# License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details

**Created by** [Mehmet Furkan KAYA](https://www.linkedin.com/in/mehmet-furkan-kaya/)