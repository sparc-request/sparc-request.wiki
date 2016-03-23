# **The Four Phases of Testing**
* Setup
* Exercise
* Verify
* Teardown

*****************************************************************************
_Good Example:_

     describe '#assign_mentor' do
       it 'sets the given user as the mentor' do
         #setup
         mentee = create(:user)
         mentor = create(:mentor)

         #exercise
         mentee.assign_mentor(mentor)
 
         #verify
         expect(mentee.mentor).not_to be_nil
       end
     end

In setup, we build the data that we need to test. Then in the exercise phase, we place the system under test. Lastly, we execute and verify that our code does what we expect it will do.

In our case, the teardown process is handled by the gem database_cleaner.

**It is recommended that you separate these processes with a new line.**
****************************************************************************************************
_Bad example:_

    describe '#debug' do
      it 'delegates to its logger with a prefix' do
        logger = double('logger')
        expect(logger).to receive(:debug).with('PREFIX: message')
        prefixed = PrefixedLogger.new(logger, 'PREFIX: ')

        prefixed.debug('message')
      end
    end

**_Why is this bad?_**

This test mixes setup and verification, will fail during teardown, and there is no explicit verify step.

***
**Principle: verify one condition per test**

     feature do
       scenario do
         #setup
         setup_some_things

         #exercise
         promote_user_to_admin
         attempt_to_visit_admin_dashboard

         #verify
         should_be_on_admin_dashboard

         #exercise (again)
         attempt_to_perform_privileged_operation

         #verify (again)
         operation_should_have_succeeded
       end
     end

This is a test smell, because it is verifying several conditions in one test

***

# Testing Antipatterns (or things to avoid)

**Test Smells**

* Obscure Tests - where it is hard to figure out exactly what is being tested
* Fragile Tests - tests which seem to break when they shouldn't
* Erratic Tests - tests that will pass or fail without you changing anything
* Test Hooks - having specific methods or branches in your production code for testing

## Obscure Tests

The "Rspec DSL Puzzle" is one particular form of obscure tests that are common in Rspec test suites. To aid in the discussion we'll use the following Rspec sample test suite:

     describe Post do
       let(:user) { build_stubbed(:user) }
       let(:title) { "Example Post" }
       subject(:post) { build_stubbed(:post, user: user, title: title) }

       describe "#slug" do
         it "generates a slug from the title" do
          expect(post.slug).to eq("example-post")
         end
       end

      describe "#author_name" do
        context "with an author" do
          let(:user) { build_stubbed(:user, name: "Willy") }

          it "returns the author's name" do
            expect(post.author_name).to eq("Willy")
          end
        end

        context "without an author" do
          before { post.user = nil }

          it "returns an anonymous author" do
            expect(post.author_name).to eq("Anonymous")
          end
        end
      end
    end


***

     describe "#slug" do
       it "generates a slug from the title" do
         expect(post.slug).to eq("example-post")
       end
     end

This line provides no context as to how a **slug** is generated. Instead, we could refactor to build the post using a factory, thus providing a bit more context:

     describe "#slug" do
       it "generates a slug from the title" do
         post = build_stubbed(:post, title: "Example Post")

         expect(post.slug).to eq("example-post")
       end
     end

The original form of the test was reliant on specific attributes of the post object, but that object was defined far from our test (in the subject line at the top of the suite).

## Mystery Guest

A "Mystery Guest" is an object defined outside your test case that is used within the test case. Mystery guests are similar to magic numbers in that they appear in our code, are clearly important, but their source and or meaning are not clear. 

<https://robots.thoughtbot.com/mystery-guest>

A common source of mystery guests is using Rails fixtures to populate test data. Often, fixtures provide very specific instances of the objects used in a test, but that specificity is found in the fixture file, not the test case.

FactoryGirl provides an alternative to fixtures that was designed to make it very easy to build objects as needed in specs with exactly the attributes needed. The build_stubbed line above is using FactoryGirl to generate the post instance.

## Tests as Documentation

<http://xunitpatterns.com/Goals%20of%20Test%20Automation.html#Tests%20as%20Documentation>

Although zero duplication is often the goal, tests are one area where this is not ideal. Instead, we want to focus on treating our Tests as Documentation. Each test case should ideally provide all the needed context within the test itself, while avoiding extraneous code that can distract from the test. This is a delicate balance to strike, but tools like FactoryGirl and extracting helper methods can certainly help abstract away the specific how of building up our test objects, while still keeping their creation explicit and traceable from the test.

_To be continued..._